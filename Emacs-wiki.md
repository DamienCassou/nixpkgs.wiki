-   [Emacs](#module-services-emacs)
-   Installing Emacs
    -   The Different Releases of Emacs
    -   Adding Packages to Emacs
    -   Installing System-Wide (NixOS only)
        -   Declarative Package Installation
        -   Installing for a particular user
    -   Advanced configuration
        -   Mixing stable and unstable packages
        -   Playing around with the Emacs compilation flags
        -   Adding a package which isn't in ELPA or MELPA
-   Running Emacs as a Service
    -   Enabling the Service
    -   Per-User Enabling of the Service
    -   Starting the client
    -   Configuring the `EDITOR` variable
-   Configuring Emacs
    -   A Major Mode for Nix Expressions
    -   Accessing man pages

Emacs {#module-services-emacs}
=====

[Emacs](http://www.gnu.org/software/emacs/) is an extensible,
customizable, self-documenting real-time display editor — and more. At
its core is an interpreter for Emacs Lisp, a dialect of the Lisp
programming language with extensions to support text editing.

Emacs runs within a graphical desktop environment using the X Window
System, but works equally well on a text terminal. Under OS X, a
"Mac port" edition is available, which uses Apple's native GUI
frameworks.

Nixpkgs provides a superior environment for running Emacs. It's simple
to create custom builds by overriding the default packages. Chaotic
collections of Emacs Lisp code and extensions can be brought under
control using declarative package management. NixOS even provides a
`systemd` user service for automatically starting the Emacs daemon.

Installing Emacs
================

Emacs can installed in the normal way for Nix. In addition, a NixOS
service can be enabled.

The Different Releases of Emacs
-------------------------------

Nixpkgs defines several basic Emacs packages. The following are
attributes belonging to the `pkgs` set:

`emacs`; `emacs24`

:   The latest stable version of Emacs 24 using the [GTK+
    2](http://www.gtk.org) widget toolkit.

`emacs24-nox`

:   Emacs 24 built without any dependency on X11 libraries.

`emacs24Macport`

:   Emacs 24 with the "Mac port" patches, providing a more native look
    and feel under OS X.

`emacs25pre`

:   A pretest version of what will become the first version of Emacs 25.

If those aren't suitable, then the following imitation Emacs editors are
also available in Nixpkgs: [Zile](https://www.gnu.org/software/zile/),
[mg](http://homepage.boetes.org/software/mg/),
[Yi](http://yi-editor.github.io/).

Adding Packages to Emacs
------------------------

Emacs includes an entire ecosystem of functionality beyond text editing,
including a project planner, mail and news reader, debugger interface,
calendar, and more.

Most extensions are gotten with the Emacs packaging system
(`package.el`) from
[Emacs Lisp Package Archive (ELPA)](https://elpa.gnu.org/),
[MELPA](https://melpa.org/),
[MELPA Stable](https://stable.melpa.org/) and [Org ELPA](http://orgmode.org/elpa.html).
Nixpkgs is regularly updated to mirror all these archives.

Under NixOS, you can continue to use `package-list-packages` and
`package-install` to install packages. You can also declare the set of
Emacs packages you need using the derivations from Nixpkgs. The rest
of this section discusses declarative installation of Emacs packages
through nixpkgs.

> **Note**
>
> This documentation describes the new Emacs packages framework in NixOS
> 16.03 (`emacsPackagesNg`) which should not be confused with the
> previous and deprecated framework (`emacs24Packages`).

The first step to declare the list of packages you want in your Emacs
installation is to create a dedicated derivation. This can be done in
a dedicated `emacs.nix` file such as:

    /*
    This is a nix expression to build Emacs and some Emacs packages I like
    from source on any distribution where Nix is installed. This will install
    all the dependencies from the nixpkgs repository and build the binary files
    without interfering with the host distribution.

    To build the project, type the following from the current directory:

    $ nix-build emacs.nix

    To run the newly compiled executable:

    $ ./result/bin/emacs
    */
    { pkgs ? import <nixpkgs> {} }:

    let
      myEmacs = pkgs.emacs;
    in
    (pkgs.emacsPackagesNgGen myEmacs).emacsWithPackages ((with pkgs.emacsPackagesNg.melpaStablePackages; [
        magit          # ; Integrate git <C-x g>
        zerodark-theme # ; Nicolas' theme
        ]) ++ (with pkgs.emacsPackagesNg.melpaPackages; [
        undo-tree      # ; <C-x u> to show the undo tree
        zoom-frm       # ; increase/decrease font size for all buffers <C-x C-+>
      ]) ++ (with pkgs.emacsPackagesNg.elpaPackages; [
        auctex         # ; LaTeX mode
        beacon         # ; highlight my cursor when scrolling
        nameless       # ; hide current package name everywhere in elisp code
      ]) ++ [
        pkgs.notmuch  # From main packages set
      ])

The first non-comment line in this file (`{ pkgs ? ... }`) indicates
that the whole file represent a function. The `let` expression below
defines a `myEmacs` binding pointing to the current stable version of
Emacs. This binding is here to separate the choice of the Emacs binary
from the specification of the required packages. The rest of the file
specifies the list of packages to install. In the example, 2 packages
(`magit` and `zerodark-theme`) are taken from MELPA stable, 2 packages
(`undo-tree` and `zoom-frm`) are taken from MELPA, 3 packages are
taken from GNU ELPA, and 1 package (`notmuch`) is taken from a nixpkgs
derivation which contains an Emacs mode.

The result of building this configuration should be an `emacs` command
which launches Emacs with all of your chosen packages in the
`load-path`. You can make sure you did it write by executing this in a
terminal:

    $ nix-build emacs.nix
    $ ./result/bin/emacs -q

by typing `M-x package-initialize` and by checking that you can use
all the packages you want in this Emacs instance. For example, try
switching to the zerodark theme through `M-x load-theme RET zerodark
RET y`.

> **Tip**
>
> A few popular extensions worth checking out are: auctex, company,
> edit-server, flycheck, helm, iedit, magit, multiple-cursors,
> projectile, and yasnippet.

The list of available packages in the various ELPA repositories can be seen with
the following commands:

    nix-env -f "<nixpkgs>" -qaP -A emacsPackagesNg.elpaPackages
    nix-env -f "<nixpkgs>" -qaP -A emacsPackagesNg.melpaPackages
    nix-env -f "<nixpkgs>" -qaP -A emacsPackagesNg.melpaStablePackages
    nix-env -f "<nixpkgs>" -qaP -A emacsPackagesNg.orgPackages

If you are on NixOS, you can install this particular Emacs for all
users by adding it to the list of system packages. Simply modify your
file `configuration.nix` to make it contain:

    {
      environment.systemPackages = [
        [...]
        (import /path/to/emacs.nix { inherit pkgs; })
      ];
    }

In this case, the next `nixos-rebuild switch` will take care of adding
your emacs to the `PATH` environment variable.

If you are not on NixOS or want to install this particular Emacs only
for yourself, you can so so in your file `~/.nixpkgs/system.nix` like
that:

    with (import <nixpkgs> {}); {
      myemacs = import /path/to/emacs.nix { inherit pkgs; };
    }

In this case, the next `nix-env -f ~/.nixpkgs/system.nix --install`
will take care of adding your emacs to the `PATH` environment
variable.

Advanced Emacs Configuration
----------------------

If you want, you can tweak the Emacs package itself from your
`emacs.nix`. For example, if you want to have a GTK+3-based Emacs
instead of the default GTK+2-based binary and remove the automatically
generated `emacs.desktop` (useful is you only use `emacsclient`), you
can change your file `emacs.nix` in this way:

    { pkgs ? import <nixpkgs> {} }:

    let
      myEmacs = pkgs.lib.overrideDerivation (pkgs.emacs.override {
        # Use gtk3 instead of the default gtk2
        withGTK3 = true;
        withGTK2 = false;
      }) (attrs: {
        # I don't want emacs.desktop file because I only use
        # emacsclient.
        postInstall = attrs.postInstall + ''
          rm $out/share/applications/emacs.desktop
        '';
      });
    in [...]

After building this file as explained above, you will get an
GTK3-based Emacs binary pre-loaded with your favorite packages.

Running Emacs as a Service
==========================

NixOS provides an optional `systemd` service which launches
[Emacs daemon](https://www.gnu.org/software/emacs/manual/html_node/emacs/Emacs-Server.html)
with the user's login session.

*Source:* `modules/services/editors/emacs.nix`

Enabling the Service
--------------------

To install and enable the `systemd` user service for Emacs daemon, add
the following to your `configuration.nix`:

    services.emacs.enable = true;
    services.emacs.package = import /home/cassou/.emacs.d { pkgs = pkgs; };

The `services.emacs.package` option allows a custom derivation to be
used, for example, one created by `emacsWithPackages`.

Ensure that the Emacs server is enabled for your user Emacs'
configuration, either by customizing the `server-mode` variable, or by
adding `(server-start)` to `~/.emacs.d/init.el`.

To start the daemon, execute the following:

    $ nixos-rebuild switch # to activate the new configuration.nix
    $ systemctl --user daemon-reload # to force systemd reload
    $ systemctl --user start emacs.service # to start the Emacs daemon

The server should now be ready to serve Emacs clients.

Starting the client
-------------------

To connect to the emacs daemon, run one of the following:

    emacsclient FILENAME
    emacsclient --create-frame  # opens a new frame (window)
    emacsclient --create-frame --tty  # opens a new frame on the current terminal

Configuring the `EDITOR` variable
---------------------------------

If `services.emacs.defaultEditor` is `true`, the `EDITOR` variable
will be set to a wrapper script which launches `emacsclient`.

Any setting of `EDITOR` in the shell config files will override
`services.emacs.defaultEditor`. To make sure `EDITOR` refers to the
Emacs wrapper script, remove any existing `EDITOR` assignment from
`.profile`, `.bashrc`, `.zshenv` or any other shell config file.

If you have formed certain bad habits when editing files, these can be
corrected with a shell alias to the wrapper script:

    alias vi=$EDITOR

Per-User Enabling of the Service
--------------------------------

In general, `systemd` user services are globally enabled by symlinks
in `/etc/systemd/user`. If the Emacs daemon is not wanted for all
users, it is possible to install the service but not globally enable
it:

    services.emacs.enable = false;
    services.emacs.install = true;

To enable the `systemd` user service for just the currently logged in
user, run:

    systemctl --user enable emacs

This will add the symlink `~/.config/systemd/user/emacs.service`.


Configuring Emacs
=================

The Emacs init file should be changed to load the extension packages at
startup:

    (require 'package)

    ;; optional. makes unpure packages archives unavailable
    (setq package-archives nil)

    (setq package-enable-at-startup nil)
    (package-initialize)

After the declarative emacs package configuration has been tested,
previously downloaded packages can be cleaned up by removing
`~/.emacs.d/elpa` (do make a backup first, in case you forgot a
package).

A Major Mode for Nix Expressions
--------------------------------

Of interest may be `melpaPackages.nix-mode`, which provides syntax
highlighting for the Nix language. This is particularly convenient if
you regularly edit Nix files.

Accessing man pages
-------------------

You can use `woman` to get completion of all available man pages. For
example, type `M-x woman RET nixos-rebuild RET`.


Note:
-----

I remove the following because I think it is incomplete and I don't want to complete it myself:

> Adding a package which isn't in ELPA or MELPA
>
> For example, the following package isn't in an Emacs package repository,
> but does contain a handy elisp file `git-modeline.el`.
>
>     { stdenv, fetchFromGitHub, emacs }:
>     stdenv.mkDerivation {
>       name = "git-emacs-20141204";
>
>       src = fetchFromGitHub {
>         owner  = "tsgates";
>         repo   = "git-emacs";
>         rev    = "5c7e8c546c7e99a2424d484b253c1581bfd7ff7d";
>         sha256 = "0g839pzmipjlv32r0gh166jn3na5d0wh2w1sia2k4yx1w0ch1bsx";
>       };
>
>       buildInputs = [ emacs ];
>
>       buildPhase = ''
>         emacs -L . --batch -f batch-byte-compile *.el
>       '';
>
>       installPhase = ''
>         install -d $out/share/emacs/site-lisp
>         install *.el *.elc $out/share/emacs/site-lisp
>       '';
>
>       meta.license = stdenv.lib.licenses.gpl2Plus;
>    }

This was converted from the xml with pandoc:

    pandoc -f docbook -t markdown --toc -s nixos/modules/services/editors/emacs.xml -o nixos-manual-emacs.md
