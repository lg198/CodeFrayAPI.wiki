# How to Write a CodeFray Controller

This guide is meant to be an all-inclusive mini-tutorial explaining how to write a controller. It will include how to download and use the API, how to create a Controller class, and how to test the controller.

## Obtaining the API

The easiest way to use the API is to install Git. You can find it [here](https://git-scm.com/downloads). After setup is complete, open your system's terminal (cmd on windows, Terminal on mac). Enter the following (type it and press enter. Don't type the '$ ', it's meant to mark lines):

    $ git version

If all goes well, the version of git should be printed.

Next, you should create a project in your IDE in which the API will reside. If you are using Intellij IDEA, I recommend creating a new module within your Controllers project.

Go back to the terminal, and navigate to the `src` directory of the project using the `cd` command.

On Windows:

    $ cd C:\Users\Layne\CoolStuff\CodeFrayAPI\src

On Mac:

    $ cd /Users/Layne/CoolStuff/CodeFrayAPI/src

Replace the path in the example above with the path to your `src` directory, using the correct slash direction.

Next, initialize an empty git repository. Make sure the `src` directory is empty!

    $ git init

Now enter these commands which will download the API to the `src` folder:

    $ git remote add origin https://github.com/lg198/CodeFrayAPI.git
    $ git pull origin master

If all goes well, when you run `ls`, you should see the following output:

    LICENSE  README.md  src

If you are on Windows, and don't have the `ls` command, use `dir`. You should see:

    08/20/2015  08:09 AM    <DIR>          .
    08/20/2015  08:09 AM    <DIR>          ..
    08/20/2015  08:09 AM                 7 .gitignore
    08/20/2015  08:09 AM             1,095 LICENSE
    08/20/2015  08:09 AM             1,080 README.md
    08/20/2015  08:09 AM    <DIR>          src
               3 File(s)          2,182 bytes
               3 Dir(s)  578,794,967,040 bytes free

