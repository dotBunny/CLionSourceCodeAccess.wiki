When the plugin generates the CMakeLists file for the project, it uses the following template by default to populate the project.

```cmake
cmake_minimum_required (VERSION 3.3)
project (UnrealEngine)
MACRO(HEADER_DIRECTORIES base_path return_list)
   FILE(GLOB_RECURSE new_list ${base_path}/*.h)
   SET(dir_list "")
   FOREACH(file_path ${new_list})
       GET_FILENAME_COMPONENT(dir_path ${file_path} PATH)
       SET(dir_list ${dir_list} ${dir_path})
   ENDFOREACH()
   LIST(REMOVE_DUPLICATES dir_list)
   SET(${return_list} ${dir_list})
ENDMACRO()
HEADER_DIRECTORIES("<<PROJECT_ROOT>>" ProjectHeaders)
HEADER_DIRECTORIES("<<UE_ROOT>>" UnrealHeaders)
include_directories(${UnrealHeaders})
include_directories(${ProjectHeaders})
file(GLOB_RECURSE Source Source/*.cpp)
file(GLOB_RECURSE SourceHeaders Source/*.h)
file(GLOB_RECURSE Plugins Plugins/*.cpp)
file(GLOB_RECURSE PluginsHeaders Plugins/*.h)
add_executable(UnrealEngine ${Source} ${SourceHeaders} ${Plugins} ${PluginsHeaders})
```

You can customize this template by going to _Edit -> Project Settings -> Plugins -> CLion -> CMakeList Template_.

* \<\<PROJECT_ROOT\>\> is replaced with the absolute path to your Project Folder (set in the same settings pane)
* \<\<UE_ROOT\>\> is replaced with the absolute path to your Unreal Engine Source Folder (set in the same settings pane)
