# Welcome to the template-grader wiki!

A simple bunch of scripts to make some basic file templates.

### Table of Contents
* [Why?](#why)
* [Configure](#configure)
* [Can I add to the project?](#can-i-add-to-the-project)
* [Commands](#commands)

# Why?

You may be asking yourself, why did he ever think this was a good idea? Well I wonder that myself too! With school so busy during the last few weeks of my diploma (March 2016) I had a little break in between assignments and projects that I thought I should do something new, cool and interesting.
Since I'm not a huge scripter, I thought it may be worth my time to start learning more about the terminal. Even though I run Windows most of the time, I almost always now work in the command line (honestly if more of the games I played came out on Linux, and Nvidia and drivers were better supported, I would make the switch to Linux instantly).
With that all said, I want to keep my programming skills going, and thought it would be a neat little project to make some scripts that would create file templates for me. This could turn into something cool, or just another project with dust on it, but either way I will learn some more about bash so that is my main goal. Plus to have some more commits on GitHub :smile:.

# Configure

How to configure your system to get this running.

Clone the repo:
    `git clone https://github.com/srepollock/template-grader ~/.templater`) 
to the 
    ~/.templater file.
Then set add to your .bashrc or .zshrc (or any other bash you are using) 
    `export PATH="$HOME/.templater/bin:$PATH"`
This will create a reference path to the destination to call the commands from.

# Can I add to the Project?

Of course! It's on GitHub so it's almost expected that you send me some pull-requests. The more files the better in my opinion. It would be cool to see what some people make up.

# Commands

    templater_help.sh
    make_html.sh [Title] > [filename].html  
    make_java.sh [ClassName] [package] > [ClassName].java
    make_cs.sh [ClassName] [namespace] > [ClassName].cs
    make_cs_unity.sh [ClassName] > [ClassName].cs
    make_ci_controller.sh [ControllerName] > [ControllerName].php
    maek_ci_model.sh [ModelName] > [ModelName].php