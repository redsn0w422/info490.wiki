# Q: Why does `print "Hello World!"` not work on the course assignment server, but work on my machine?

# A: The course server uses Python3, which updated the `print` syntax to be more function-like: `print("Hello World")`. Here's how to use Python3 and 2 together on a MacOS machine:

Initially, if you run `python --version`, you should see this: 

![image](https://cloud.githubusercontent.com/assets/3170794/20890173/92bc01fa-bacb-11e6-905c-263d541d62f8.png)

This means that you are currently running Python version 2.7, but not version 3+. For example, if we enter the interpreter, and run some code, it is clear that we're not in Python 3.

![image](https://cloud.githubusercontent.com/assets/3170794/20890223/b8843cf4-bacb-11e6-8497-f51c557f19ba.png)

However, if we run the same code in a terminal on the course assignment server, we can see that we're running different versions of Python:

![image](https://cloud.githubusercontent.com/assets/3170794/20890329/14cf0944-bacc-11e6-83ce-4b56ed207adb.png)

Now, it may not matter for calls to `print`, but if you are trying to run any class code locally, its best to use the same version as the course. To get started, navigate to [Homebrew's website](http://brew.sh/) to install Homebrew, a package manager for MacOS. It'll ask you to paste this into your terminal:

`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

After that, 

