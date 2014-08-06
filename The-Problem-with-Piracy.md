# The Problem with Piracy

## A Story of Tweaks

The world of iOS jailbreak is a fragile ecosystem. Much of the software that is available includes what are known as tweaks. Like add-ons for web browsers, tweaks modify the behavior of the app that they target. And just like add-ons, if not design properly, tweaks can cause the targetted app to behave oddly, or worse, to crash.

When just one tweak is targetting a given app, it only needs to worry about working properly with just that app. When two tweaks target the same app, they have to work with both the targetted app, *and* with each other. When three or more tweaks target the same app... things can get complicated pretty quickly.

Sometimes, for whatever reason, it simply is not possible for two tweaks to work together. Say we have two tweaks that won't work together, packaged as Package X and Package Y. To prevent a user from accidentally installing the two tweaks together, the developer of Package X can add a rule to the package, stating:

     I conflict with Package Y

Dpkg, the package tool behind Cydia, will see this rule and either warn the user or automatically uninstall Package Y to prevent issues.

So far, so good.

## Pirates Break the System

Many of the piracy repositories rename packages. One reason they do this is so that users do not receive notices of updates that they cannot install.

Say a user has two repositories enabled: Repo A, which has a legal copy of Package X, and Repo B, which has a pirated copy. If the user installs the pirated copy, and then an update to the legal version is released, the user will receive a notification of the update but will not be able to install it (since they haven't bought the package). By changing the name of the package, this issue goes away.

## What's in a Name?

Dpkg uses names to identify packages. If a package's name is changed, dpkg will see it as a different package.

If a piracy repository releases a copy of Package Y renamed as Package lol.Y, and a user installs Package lol.Y, and then tries to install Package X... dpkg will happily allow it.

Why?

Package X's rule stated:

    I conflict with Package Y

... it did not say:

    I conflict with Package lol.Y

## Pirates Try to Fix It

A smart piracy reporitory will update the rule so their own pirated copies will work with each other. So a pirated copy of Package X, Package lol.X, might contain two rules:

    I conflict with Package Y
    I conflict with Package lol.Y

The user can install Package lol.X instead of Package X, and then dpkg will properly warn the user if they try to install either Package Y or Package lol.Y.

## But...

What happens, though, if the user, having now installed Package lol.X, enables a third repository, piracy repository Repo C, and tries to install Repo C's version of Package Y, called Package wtf.Y?

Dpkg allows it.... afterall, its name is Package wtf.Y, not Package Y or Package lol.Y.

## The Bottom Line

No matter what your reason for pirating is, if you use pirated packages, there is the possiblity that you will experience issues that you would not have experienced had you installed legal copies.

If you're going to pirate, don't. If you're still going to pirate, never enable more than one piracy repository.

If you are pirating in order to try out a package before purchasing, never have more than one pirated package installed at a time. Even with just one pirated package installed, though, it is still possible that you will run into issues that do not exist in the legal copy.