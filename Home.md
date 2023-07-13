# General info

## What is Thymus?

Thymus is a network configurations browser. It facilitates navigation through huge configuration files, research of several files simultaneously, and so on.

Made by a network engineer for network engineers!

## Target audience

Network engineers of all kinds. If you spend your time scrolling network configurations in your favorite text editor, Thymus is for you.

It is understandable, that in cases when an engineer has full access to a real network device or at least to a virtual one, it is more convenient to use this method. However, it is not always possible. Lots of engineers do not have any access to real networks. In some cases, it is problematic to deploy a virtual lab or even impossible.

## What Thymus can do?

Thymus understands the structure of a configuration file, parses it, and builds an abstract syntax tree. So it offers the next options:

* You can navigate all available sections with the command line.
* There is an auto-completion for your inputs that facilitates your navigation.
* You can show a distinct section (output it on a screen) or save it to a file.
* An output can be filtered with regular expressions (PCRE).
* The command line supports piping, so you can combine different commands together. Say, you can show the exact section, filter some lines, and save them to a file with one command.
* The set of commands for piping is broad and can compete with sets from supported network platforms.
* You can compare two configurations (full or selected sections) for the same platform and see what changed.
* All outputs are highlighted.

It is under ongoing development, and there will be new features, especially in the configuration analysis field.

## TUIer? CLIer?

TUI stands for Text-based User Interface. Simply speaking, it is a GUI, but inside your terminal (cmd.exe, PowerShell, GnomeTerminal, iterm2, etc.). All modern terminals support features required by Thymus. For the case when a terminal does not support extensive drawing and mouse, we created a CLI version. It supports all the same stuff as TUI does (except the pager at this moment).

## Misc

* *Why can't I edit my configuration?* Well, it is a bloody good question! At this moment, Textual does not support a widget with text editing capabilities. As soon they implement it, Thymus will become a full-blown editor!
* *I encountered some glitches and this is annoying!* Understandable, but it is ok for the early alpha! Please, create an Issue, and we will try to help you with this problem! Also, Thymus is open-sourced and written in a popular language (Python), so you can fix your issue or even add new functionality by yourselves! Just create a pull request, we promise to consider it ASAP.
* *Can I offer something?* Yes, the best way is to reach us via Twitter or Telegram (the links are in README).


