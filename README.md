# Lukáš's Dotfiles

This repository contains my personal configuration files for my Linux (Ubuntu) environment.

## What's Inside?

* **`.bashrc`**: My main shell configuration. It includes:
    * **Custom Aliases**: Shortcuts for common commands like `ll` (for `ls -alF`) and `update` (for system upgrades).
    * **Custom Prompt**: A colorful `PS1` prompt for better readability.

## How to Use

To use these configs, you can copy them to your home directory:

```bash
# Back up your existing .bashrc first!
mv ~/.bashrc ~/.bashrc.bak

# Copy the new config file
cp .bashrc ~/
