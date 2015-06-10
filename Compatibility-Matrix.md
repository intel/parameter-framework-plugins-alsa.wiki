At the top: parameter-framework core versions

On the left: alsa plugin versions.
 - X have been successfully tested
 - :skull: are known to be incompatible
 - Unmarked are untested and might or might not work

For linux (cmake):

 PF core version                 | v2.3.* - v2.5.* | v2.6.*  |
:---------------------------------|:---------------:|:-------:|
 [v1.0.0](../releases/tag/v1.0.0) | X               |         |
 [v1.0.1](../releases/tag/v1.0.0) |                 | X       |

For Android (Android.mk):

 PF core version                 | v2.3.* - v2.5.*   | v2.6.*          |
:---------------------------------|:-----------------:|:---------------:|
 [v1.0.0](../releases/tag/v1.0.0) | X                 | :skull:         |
 [v1.0.1](../releases/tag/v1.0.0) | :skull:           | X               |


Note: Parameter Framework v2.6.0 introduced an non retro compatible change
in the android build system.
