# Qt Creator Meson build plugin

This is still a work in progress, here are few answers to questions you might ask yourself:

- How to build?
Clone this repository and checkout mesonbuild-plugin branch then follow regular Qt Creator CMake build process [as explained here](https://github.com/jeandet/qt-creator/tree/mesonbuild-plugin#building-qt-creator-with-cmake).

- Are there any binaries?
Yes, you can test this plugin by downloading one of the available binaries [here](https://github.com/jeandet/qt-creator/actions), just pick the latest build.

- I followed one of the previous step but don't any meson support in Qt Creator?
That's normal, since this plugin is experimental it's disabled by default, you have to enable Meson build plugin in Qt Creator plugins settings.

- Can I ask for features or complain about bugs?
Yes sure, write an issue and I'll be happy to fix or improve this plugin. 

- What does it does?
  - it allows to manage different versions of Ninja and Meson and associate them with Qt Creator kits.
  - it configures your build with both kit settings (compilers, Qt SDK, cmake) and user settings, kit setup is achieved with machine files.
  - it can use either build directory introspection files or use ```meson introspect``` to model your project.
  - it instructs Qt Creator code model with introspection data to get nice contextual completion.
  - it parses meson and ninja output to extract warnings and errors and give links to source files.

- Which features are planned?
  - an option to change project tree layout to change from Build System view to File System view.
  - allow user to customize generated machine files, see [#1](https://github.com/jeandet/qt-creator/issues/1).
  - several locator commands, see [#2](https://github.com/jeandet/qt-creator/issues/2).
  - handle cross compilation for both OS and bare metal MCU, see [#3](https://github.com/jeandet/qt-creator/issues/3).
  - some integration of wrap, I've no clear plans yet...

- which features I won't implement?
  - a meson file parser, this takes too much time and is really hard to do well, since Qt Creator is compatible with [LSP](https://langserver.org/) a parser could be written as independent project that all IDE could use.
  - maybe others I don't know yet...