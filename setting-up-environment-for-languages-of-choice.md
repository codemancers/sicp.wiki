# Haskell

- follow instructions to install glasgow haskell compiler and friends from here: http://ghcformacosx.github.io/
- setup PATH like this: https://github.com/iffyuva/dot-files/commit/f1f60a8

# Scheme

to install it, on Apple OSX using Homebrew:

```sh
  brew tap x11
  brew cask install xquartz
  brew install mit-scheme
  brew install with-readline
```

you will see `/usr/local/bin/scheme` linked to mit-scheme under Homebrew's cellar  

can run `with-readline scheme` to get a basic REPL with readline support.    

the file extension for scheme is `scm`  
opening a `scm` file in emacs should give the `scheme` mode by default  

can type `M-x run-scheme` to run a scheme process. emacs buffer is named `*scheme*`    
can type `C-c C-l` to load a file inside the emacs `*scheme*` buffer  