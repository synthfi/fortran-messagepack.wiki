# fortran-messagepack
This library exposes MessagePack utilities with OOP via a single module called `messagepack`. This module relies upon `iso_fortran_env` and `ieee_arithmetic`. Interaction with the library is done with the `msgpack` class.

```fortran
program test
    use messagepack
    implicit none

    class(msgpack), allocatable :: mp

    mp = msgpack()
end program
```

An abstract base class called `mp_value_type` is used to represent MessagePack data. A pointer type called `mp_value_type_ptr` is used to support the "container-like" formats that contain other MessagePack values. The following derived types are exposed to the user:

| Derived Type | MessagePack Format Family | Associated Fortran Types |
| --- | --- | --- |
| mp_nil_type | nil | - |
| mp_bool_type | bool | logical |
| mp_int_type | int | integer(kind=int64) |
| mp_float_type | float | real(kind=real32), real(kind=real64) |
| mp_str_type | str | character(:) |
| mp_bin_type | bin | byte, dimension(:) |
| mp_arr_type | array | mp_value_type_ptr |
| mp_ext_type | ext | byte, dimension(:) |
| mp_timestamp_type | ext built-in | - |
| mp_map_type | map | mp_value_type_ptr, mp_value_type_ptr |

Data that is unpacked with be stored with these classes, and data that is to be packed must be assembled with these classes.

## Unpacking
