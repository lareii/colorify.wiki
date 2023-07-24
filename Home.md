Welcome to the colorify wiki!

# Introduction
colorify is a package that allows you to produce colorful output using ANSI codes for the [Jule Programming Language](https://jule.dev).

Here is an example:
```rs
// include the package
use colorify::colorify::{Style, Foreground, colorify}

fn main() {

  // create a variable named "style" using the Style struct
  let style = Style{
    fg: Foreground.BrightBlack
  }

  // colorify your text with your style and print it
  outln(
    colorify("Hello, world!", style)
  )

}
```

# Quick Start
In this section, we'll learn how to use the colorfiy package in a project we created from scratch. \
Please make sure you're using the latest version of JuleC.

## Creating Project Directory
First of all, we need to create a directory to store the files of our Jule project in. \
Open a terminal where we want to create the project directory and type the following commands in the terminal:
```
$ mkdir hello-colorify
$ cd hello-colorify
```

Okay, we have created our base directory and changed our working directory. \
[*]()Now let's use the following command to create the main file of our Jule project:
```
$ touch main.jule
```

[*]()Now we need to clone the colorify package with this command:
```
$ git clone https://github.com/lareii/colorify.git
```

Our project structure should be like this right now:
```
hello-colorify/
├─ colorify/
└─ main.jule
```

\
Done! We're just created our project directory. Let's use it!

## Using colorify Package
