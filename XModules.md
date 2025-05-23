# [XMaterial](https://github.com/CryptoMorin/XSeries/blob/master/src/main/java/com/cryptomorin/xseries/XMaterial.java)

* Supports changed material names for 1.8 up to the latest version.
* Since this class is widely used, some version related functions are in this class. supports(int) - getVersion(), getMajorVersion(String)
* ID (Magic Value) and ItemStack data support.
* Matching materials names with newer and older names.
* Support for duplicated names.
* Support for damageable items.
* Item and Material parser.
* Comparing XMaterial with an ItemStack.
* Material name cleanup for all the methods.
* Java 8 techniques for optimization.
* XMaterial is not related to BlockState, BlockData or MaterialData. You cannot do anything that is related to blocks with this. Adding support for every single block's data is craziness. Use XBlock instead.
* [XMaterial v1 Resource](https://www.spigotmc.org/threads/1-8-to-1-13-itemstack-material-version-support.329630/)