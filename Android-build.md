Make sure the Android NDK has built the *shaderc* library

From [Android developer](https://developer.android.com/ndk/guides/graphics/shader-compilers.html#integrating)
```
../../../ndk-build NDK_PROJECT_PATH=. APP_BUILD_SCRIPT=Android.mk \
APP_STL:=<stl_version> APP_ABI=all libshaderc_combined
```