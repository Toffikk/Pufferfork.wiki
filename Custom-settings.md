***This page serves as a documentation of currently available system properties / startup flags added by Pufferfork***

### System properties

> [!TIP]
> All system properties have to have `-D` appended in front of them and *must* be put BEFORE the `-jar`


#### Pufferfish.disableSIMDVersionLimit
*default*: `unset`

*description*: When set, disables the min/max java version check on startup for SIMD optimizations allowing it to run on otherwise untested systems
> [!WARNING]
> This property is *unsupported* and performance/stability issues may occur until the vector API leaves incubator.
> IF you encounter any severe issues, please report them on the bug tracker



### Startup flags

> [!TIP] 
> All startup flags listed below *must* be specified AFTER the `-jar`

#### `--pufferfish` / `--pufferfish-settings`
*default*: `pufferfish.yml`

*description*: Can be used to specify a custom directory / config file for Pufferfish/Pufferfork config yml