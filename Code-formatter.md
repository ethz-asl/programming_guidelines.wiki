## Auto Formatter for Sublime Text
[Sublime Text](https://www.sublimetext.com/) is our preferred development environment. Please visit [this page](https://github.com/ethz-asl/mav_tools/wiki/Sublime-Text-Editor) for instructions on how to install Sublime Text and set up autoformatting through the [Clang Format](https://packagecontrol.io/packages/Clang%20Format) package.

## Auto Formatter for Eclipse
1. Download the [style sheet](https://raw.github.com/ethz-asl/programming_styleguide/master/formatter/eclipse_style.xml) to some location
2. Start Eclipse
3. Select Window->Preferences->C/C++->Code Style->Formatter
4. Click Import...
5. Select eclipse_style.xml from the location used in step 1
6. Click OK

## Auto Formatter for Emacs
1. Download the [style sheet](https://raw.github.com/ethz-asl/programming_styleguide/master/formatter/emacs_style.el) to some location
2. Add the file to your emacs path

## Modelines
kate: replace-tabs off; tab-width 4; indent-width 4; tab-indents true; indent-mode normal
vim: ts=4:sw=4:noexpandtab
