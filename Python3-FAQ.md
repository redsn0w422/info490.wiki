# Q: Why does `print "Hello World!"` not work on the course assignment server, but work on my machine?

# A: The course server uses Python3, which updated the `print` syntax to be more function-like: `print("Hello World")`. 

## Here's how to use Python3 and 2 together on a MacOS machine:

Initially, if you run `python --version`, you should see this: 

![image](https://cloud.githubusercontent.com/assets/3170794/20890173/92bc01fa-bacb-11e6-905c-263d541d62f8.png)

This means that you are currently running Python version 2.7, but not version 3+. For example, if we enter the interpreter, and run some code, it is clear that we're not in Python 3.

![image](https://cloud.githubusercontent.com/assets/3170794/20890223/b8843cf4-bacb-11e6-8497-f51c557f19ba.png)

However, if we run the same code in a terminal on the course assignment server, we can see that we're running different versions of Python:

![image](https://cloud.githubusercontent.com/assets/3170794/20890329/14cf0944-bacc-11e6-83ce-4b56ed207adb.png)

Now, it may not matter for calls to `print`, but if you are trying to run any class code locally, its best to use the same version as the course. Before we get started, if you haven't already (or don't remember if you did), it's recommended to run `xcode-select --install` to make sure packages like `git` and `ruby` are installed, two major dependencies needed to proceed with the installation.

To get started, navigate to [Homebrew's website](http://brew.sh/) to install Homebrew, a package manager for MacOS. It'll ask you to paste this into your terminal:

`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

After that, if you type in `brew` you should see the following:

![image](https://cloud.githubusercontent.com/assets/3170794/20891164/3919bb3e-bacf-11e6-9440-56f250fc182d.png)

To make sure you're going to install the right package, you can run `brew search python3` before installing:

![image](https://cloud.githubusercontent.com/assets/3170794/20891210/633e35c0-bacf-11e6-8d73-92d419a35666.png)

This means that `python3` is a package that I can install to my machine. To install the package, you want to run `brew install python3`. During the installation screen, you may see this message:

![image](https://cloud.githubusercontent.com/assets/3170794/20891262/94031982-bacf-11e6-9317-fa3d311f7851.png)

However, at the beginning, you should have ran `xcode-select --install` anyways, so you shouldn't run into any problems. If the installation is taking a while, don't worry - homebrew downloads the source code for python3 and compiles it from source, and then places it in the appropriate directory. After homebrew completes the installation process, you will see this screen:

![image](https://cloud.githubusercontent.com/assets/3170794/20891419/22a8d38e-bad0-11e6-83f3-cb580eb14e69.png)

This is informing you that `pip3` has also been installed, so if you want to install packages like `numpy`, `pandas`, or `scikit-learn`, you can do so with `pip3 install <package>`. Also, homebrew installed various .app files for you as well, so if you want to run the IDLE with Python 3, you want to run `brew linkapps python3.` This is the screen you'll see if you choose to do so:

![image](https://cloud.githubusercontent.com/assets/3170794/20891494/6e8f9b5c-bad0-11e6-8c87-dbcd9b328748.png)

You should now have Python 3 installed, along with Python 2! To prevent any weird conflicts, I also recommend you do `brew install python`, to make sure that the homebrew version of python3 doesn't conflict with the built-in version of python2 on your machine. After doing so, you can execute both versions of Python from the command line using either `python3` or `python`, and `pip3` or `pip` for installing packages. You can interact with the installed versions in exactly the same way - for example, to run a `.py` called `test.py` with Python 3, you can run `python3 test.py`.

![image](https://cloud.githubusercontent.com/assets/3170794/20891595/d832802e-bad0-11e6-8232-476cc89243c5.png)

Note: homebrew is a really powerful package manager. To learn more about all the different things you can do, I recommend reading more on their [website](http://brew.sh/).


