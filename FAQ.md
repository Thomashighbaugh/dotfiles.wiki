## "But Why No Submodules?!"

In this case, the avoidance of a useful, if badly documented, git feature known as submodules is due to **the nature of a dotfiles repository**. Were my awesomewm configuration (for example) pulled in as a submodule, I would **still have to symlink it to** `.config/awesome` which has the potential to break and/or find some other means of frustrating me, whereas having the installation script pull the repo into the `.config/awesome` directory directly mitigates that and I can easily then add it to my `myrepos` configuration to insure when batch committing repositories related to my dotfiles, which generally I seek avoiding as I should just be committing to each as I change things directly in the repository at the time I am so changing them. `myrepos` serves as a backup for critical moments before a reinstall or bed time, to give some examples.

## "Why Not Use [insert dotfiles manager] or stow"?

Because I prefer having the control provided exclusively through homerolled scripts. I can do a lot more than the `symlink` farms that are most dotfiles management applications and don't need to have hidden directories mirroring my home in this repo, which is tacky and can be a pain to deal with in certain situations. 

## Why Aren't Your Dotfiles on awesome-dotfiles?

Because evidently my verbiage of tailoring these files specifically to my own use case meant these were "not the right fit". I suspect the reasoning to be something else but am unsure what that could be. Maybe because I don't like or use GNU's stow? 

## Why Do the Installation Scripts Also Install Packages 

I don't often reinstall my dotfiles, nor do I "try out" other peoples configurations whole sale (like they warn you not to, sue me for listening)