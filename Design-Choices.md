# Panko

This document explains how Panko works and its design choices.

In short, Panko, is a serializer for ActiveRecord objects (it can't serialize any other object), which strives for high performance & simple API (which is inspired by ActiveModelSerializers).

Its performance is achieved by:

* `Oj::StringWriter` - I will elaborate later.
* Type casting — instead of relying on ActiveRecord to do its type cast, Panko is doing it by itself.
* Figuring out the metadata, ahead of time — therefore, we ask less questions during the `serialization loop`.


## Serialization overview

First, let's start with overview. Let's say we want to serialize `User` object, which has
`first_name`, `last_name`, `age`, and `email` properties.

The serializer definition will be something like this:

```ruby
class UserSerializer < Panko::Serializer
  attributes :name, :age, :email
  
  def name
    "#{object.first_name} #{object.last_name}"
  end
end
```

And the usage of this serializer will be:

```ruby
# fetch user from database
user = User.first

# create serializer, with empty options
serializer = UserSerilizer.new

# serialize to JSON
serializer.serialize_to_json(user)
```

Let's go over the steps that Panko will execute behind the scenes for this flow.
_I will skip the serializer definition part, because it's fairly simple and straightforward (see `lib/panko/serializer.rb`)_

First step, while initializing the UserSerializer, we will create a **Serialization Descriptor** for this class.
Serialization Descriptor's goal is to answer those questions:

* Which fields do we have? In our case, `:age`, `:email`
* Which method fields do we have? In our case `:name`
* Which associations do we have (and their serialization descriptors)

The serialization description is also responsible for filtering the attributes (`only` \ `except`).

Now, that we have the serialization descriptor, we are finished with the Ruby part of Panko, and all we did here is done in *initialization time* and now we move to C code.

In C land, we take the `user` object and the serialization descriptor, and start the serialization process which is separated to 4 parts:

* Serializing Fields - looping through serialization descriptor's `fields` and read them from the ActiveRecord object (see `Type Casting`) and write them to the writer.
* Serializing Method Fields - creating (a cached) serializer instance, setting its `@object` and `@context`, calling all the method fields and writing them to the writer.
* Serializing associations — this is simple, once we have fields + method fields, we just repeat the process.

Once this is finished, we have nice JSON string.
Now let's dig deeper.

## Interesting parts

### Oj::StringWriter

If you read the code of ActiveRecord serialization code in Ruby, you will observe this flow:

1. Get an array of ActiveRecord objects (`User.all` for example)
2. Build new array of hashes where each hash is `User` with the attributes we selected
3. The JSON serializer, takes this array of hashes and loop them, and converts it to JSON string

This entire process is expensive in terms of Memory & CPU, and this where the combination of Panko and Oj::StringWriter really shines. 

In Panko, the serialization process of the above is:

1. Get an array of ActiveRecord objects (`User.all` for example)
2. Create `Oj::StringWriter` and feed the values to it, via `push_value` / `push_object` / `push_object` and behind the scene, `Oj::StringWriter` will serialize the objects incrementally into a string.
3. Get from `Oj::StringWriter` the completed JSON string — which is a no-op, since `Oj::StringWriter` already built the string.

### Figuring out the metadata, ahead of time.

Another observation I noticed in the ruby serializers is that they ask and do a lot in a serialization loop: 

* Is this field a method? is it a property?
* Which fields and associations do I need for the serializer to consider the `only` and `except` options
* What is the serializer of this has_one association?

Panko tries to ask the bare minimum in serialization by building `Serialization Descriptor` for each serialization and caching it.

The Serialization Descriptor will do the filtering of `only` and `except` and will check if a field is a method or not (therefore Panko doesn't have list of `attributes`)


### Type Casting

This is the final part, which helped yield most of the performance improvements.
In ActiveRecord, when we read a value of attribute, it does type casting of the DB value to its real ruby type.

For example, time strings are converted to Time objects, Strings are duplicated, and Integers are converts from their values to Number.

This type casting is really expensive, as it's responsible for most of the allocations in the serialization flow and most of them can be "relaxed".

If we think about it, we don't need to duplicate strings or convert time strings to time objects or even parse JSON strings for the JSON serialization process.

What Panko does is that if we have ActiveRecord type string, we won't duplicate it.
If we have an integer string value, we will convert it to an integer, and the same goes for other types.

All of these conversions are done in C, which of course yields a big performance improvement.

#### Time type casting
While you read Panko source code, you will encounter the time type casting and immediately you will have a "WTF?" moment.

The idea behind the time type casting code relies on the end result of JSON type casting — what we need in order to serialize Time to JSON? UTC ISO8601 time format representation.

The time type casting works as follows:

* If it's a string that ends with `Z`, and the strings matches the UTC ISO8601 regex, then we just return the string.
* If it's a string and it doesn't follow the rules above, we check if it's a timestamp in database format and convert it via regex + string concat to UTC ISO8601 - Yes, there is huge assumption here, that the database returns UTC timestamps — this will be configureable (before Panko official release).
* If it's none of the above, I will let ActiveRecord type casting do it's magic.


## Performance - results

### Real world scenario

* For serializer with 52 attributes, where 8 attributes are method fields, I observed 54% performance improvement (both average and 99th percentile) in serializing 7,800 objects.
* In deep nested serializer with associations, I observed 20% performance improvement while serializing 6,700 objects.

_Those benchmarks, ran on my laptop - MacBook Pro, with wrk, in Rails 4.2.9 + Puma.
The comparison is against, ActiveModelSerializers 0.9.7_

_I will do proper benchmarking, on two separate machines, in production-like environment_

### Microbenchmarks

Those results, are from Travis CI and they are micro benchmarks.
The code for them is available in `benchmarks/` folder.

In summary, we see:

* 5x to 10x improvements over ActiveModelSerializers 0.9.7
* Less memory allocated, for example: HasOne with 14,000 objects - From 574,009 to 28,322 allocations.
* In type casting benchmarks, Panko is 2x to 6x faster while on UTC Time type casting we show nearly 27x improvement. 

**ActiveModelSerializers 0.9.7**

```
+-------------------------+--------+-----------------+
| Benchmark               | ip/s   | allocs/retained |
+-------------------------+--------+-----------------+
| AMS_HasOne_Posts_14000  | 0.68   | 574009/112001   |
| AMS_HasOne_Posts_50     | 206.98 | 2057/400        |
| AMS_Simple_Posts_14000  | 1.89   | 280007/84000    |
| AMS_Simple_Posts_50     | 579.98 | 1007/300        |
| AMS_Except_Posts_14000  | 0.62   | 560007/70000    |
| AMS_Except_Posts_50     | 209.31 | 2007/250        |
| AMS_Include_Posts_14000 | 0.66   | 574007/112000   |
| AMS_Include_Posts_50    | 202.88 | 2057/400        |
+-------------------------+--------+-----------------+
```


**Panko - Serializing to JSON**
_same data as ActiveModelSerializers 0.9.7_

```
+----------------------------------------+----------+-----------------+
| Benchmark                              | ip/s     | allocs/retained |
+----------------------------------------+----------+-----------------+
| Panko_HasOne_Posts_14000               | 5.16     | 28322/34        |
| Panko_HasOne_Posts_50                  | 1,921.92 | 108/0           |
| Panko_Simple_Posts_14000               | 14.7     | 28/9            |
| Panko_Simple_Posts_50                  | 4,983.11 | 8/0             |
| Panko_SimpleWithMethodCall_Posts_14000 | 10.18    | 51/19           |
| Panko_SimpleWithMethodCall_Posts_50    | 3,122.25 | 8/0             |
| Panko_Except_Posts_14000               | 5.94     | 28059/18        |
| Panko_Except_Posts_50                  | 2,000.76 | 108/0           |
| Panko_Include_Posts_14000              | 5.08     | 28008/0         |
| Panko_Include_Posts_50                 | 1,621.86 | 108/0           |
+----------------------------------------+----------+-----------------+
```

**ActiveRecord - Type Casting**

```
+--------------------------------------------------------------------------------------+--------------+-----------------+
| Benchmark                                                                            | ip/s         | allocs/retained |
+--------------------------------------------------------------------------------------+--------------+-----------------+
| ActiveRecord::Type::String_TypeCast                                                  | 1,370,916.18 | 3/0             |
| ActiveRecord::Type::String_NoTypeCast                                                | 1,870,203.17 | 1/0             |
| ActiveRecord::Type::Text_TypeCast                                                    | 1,367,229.05 | 3/0             |
| ActiveRecord::Type::Text_NoTypeCast                                                  | 1,984,543.45 | 1/0             |
| ActiveRecord::Type::Integer_TypeCast                                                 | 4,345,258.52 | 0/0             |
| ActiveRecord::Type::Integer_NoTypeCast                                               | 5,334,606.31 | 0/0             |
| ActiveRecord::Type::Float_TypeCast                                                   | 963,485.73   | 0/0             |
| ActiveRecord::Type::Float_NoTypeCast                                                 | 1,977,545.76 | 0/0             |
| ActiveRecord::Type::Float_TypeCast                                                   | 975,807.08   | 0/0             |
| ActiveRecord::Type::Float_NoTypeCast                                                 | 1,946,103.12 | 0/0             |
| ActiveRecord::Type::Boolean_TypeCast                                                 | 2,688,596.35 | 1/0             |
| ActiveRecord::Type::Boolean_NoTypeCast                                               | 3,148,371.25 | 1/0             |
| ActiveRecord::Type::Boolean_TypeCast                                                 | 2,710,408.13 | 1/0             |
| ActiveRecord::Type::Boolean_NoTypeCast                                               | 3,198,979.65 | 1/0             |
| ActiveRecord::ConnectionAdapters::PostgreSQL::OID::Integer_TypeCast                  | 4,342,172.01 | 0/0             |
| ActiveRecord::ConnectionAdapters::PostgreSQL::OID::Integer_NoTypeCast                | 5,390,684.35 | 0/0             |
| ActiveRecord::ConnectionAdapters::PostgreSQL::OID::Float_TypeCast                    | 804,805.92   | 0/0             |
| ActiveRecord::ConnectionAdapters::PostgreSQL::OID::Float_NoTypeCast                  | 1,853,420.47 | 0/0             |
| ActiveRecord::ConnectionAdapters::PostgreSQL::OID::Float_TypeCast                    | 916,967.77   | 0/0             |
| ActiveRecord::ConnectionAdapters::PostgreSQL::OID::Float_NoTypeCast                  | 1,861,936.89 | 0/0             |
| ActiveRecord::ConnectionAdapters::PostgreSQL::OID::Json_TypeCast                     | 270,735.23   | 7/0             |
| ActiveRecord::ConnectionAdapters::PostgreSQL::OID::Json_NoTypeCast                   | 3,237,049.29 | 0/0             |
| ActiveRecord_Time_TypeCast_WithISO8601                                               | 34,446.2     | 34982/3400      |
| (GMT+00:00) UTC_ActiveRecord::ConnectionAdapters::PostgreSQL::OID::DateTime_TypeCast | 20,291.73    | 79/18           |
+--------------------------------------------------------------------------------------+--------------+-----------------+

```

**Panko - Type Casting**
_again, same result as ActiveRecord_

```
 +----------------------------------------------------------------------------------------+--------------+-----------------+
| Benchmark                                                                              | ip/s         | allocs/retained |
+----------------------------------------------------------------------------------------+--------------+-----------------+
| ActiveRecord::Type::String_TypeCast                                                    | 2,241,012.66 | 2/0             |
| ActiveRecord::Type::String_NoTypeCast                                                  | 6,689,736.83 | 0/0             |
| ActiveRecord::Type::Text_TypeCast                                                      | 2,296,722.23 | 2/0             |
| ActiveRecord::Type::Text_NoTypeCast                                                    | 6,565,436.97 | 0/0             |
| ActiveRecord::Type::Integer_TypeCast                                                   | 5,239,416.54 | 0/0             |
| ActiveRecord::Type::Integer_NoTypeCast                                                 | 6,619,727.1  | 0/0             |
| ActiveRecord::Type::Float_TypeCast                                                     | 4,830,043.48 | 0/0             |
| ActiveRecord::Type::Float_NoTypeCast                                                   | 6,409,895.02 | 0/0             |
| ActiveRecord::Type::Float_TypeCast                                                     | 4,003,447.67 | 1/0             |
| ActiveRecord::Type::Float_NoTypeCast                                                   | 6,305,224.7  | 0/0             |
| ActiveRecord::Type::Boolean_TypeCast                                                   | 5,671,279.08 | 0/0             |
| ActiveRecord::Type::Boolean_NoTypeCast                                                 | 6,456,827.32 | 0/0             |
| ActiveRecord::Type::Boolean_TypeCast                                                   | 6,057,694.78 | 0/0             |
| ActiveRecord::Type::Boolean_NoTypeCast                                                 | 6,517,656.68 | 0/0             |
| ActiveRecord::ConnectionAdapters::PostgreSQL::OID::Integer_TypeCast                    | 5,373,289.38 | 0/0             |
| ActiveRecord::ConnectionAdapters::PostgreSQL::OID::Integer_NoTypeCast                  | 6,417,288.54 | 0/0             |
| ActiveRecord::ConnectionAdapters::PostgreSQL::OID::Float_TypeCast                      | 4,956,203.1  | 0/0             |
| ActiveRecord::ConnectionAdapters::PostgreSQL::OID::Float_NoTypeCast                    | 6,545,945.94 | 0/0             |
| ActiveRecord::ConnectionAdapters::PostgreSQL::OID::Float_TypeCast                      | 3,991,303.47 | 1/0             |
| ActiveRecord::ConnectionAdapters::PostgreSQL::OID::Float_NoTypeCast                    | 6,765,806.12 | 0/0             |
| ActiveRecord::ConnectionAdapters::PostgreSQL::OID::Json_TypeCast                       | 232,377.05   | 7/0             |
| ActiveRecord::ConnectionAdapters::PostgreSQL::OID::Json_NoTypeCast                     | 6,314,002.0  | 0/0             |
| Panko_Time_TypeCast                                                                    | 934,052.05   | 1/0             |
| (GMT+00:00) UTC_ActiveRecord::ConnectionAdapters::PostgreSQL::OID::DateTime_TypeCast   | 1,955,733.15 | 0/0             |
| (GMT+00:00) UTC_ActiveRecord::ConnectionAdapters::PostgreSQL::OID::DateTime_NoTypeCast | 1,896,977.27 | 0/0             |
+----------------------------------------------------------------------------------------+--------------+-----------------+
```
 