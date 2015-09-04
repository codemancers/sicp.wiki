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


# Racket

Easy
- Use `brew install racket`

Longer
- Download the "Minimal Racket" from http://racket-lang.org/download/. Select platform as Mac OSX 64-bit
- Copy the entire extracted folder into `~/racket`. Ensure that in `~/racket`, the top-level folders are:

```
README.txt
bin
collects
doc
etc
include
lib
man
share
```

- Include the executables in path like:

```
export PATH = "~/racket/bin:$PATH"
```


#Clojure
(setup for emacs driven development)

Basically will need `clojure`, `nREPL` and `cider` 

- Install leiningen (this will have both clojure and nREPL and many more stuff)

```
brew install leiningen
```

- to install [cider](https://github.com/clojure-emacs/cider), add this on `Cask` file
```
(depends-on "cider")
```

### To Run

- create a file `ex1.clj`
-  start with a namespace 
```
(ns sicp.ch1)
```
- write a function

```
(defn square
  [num]
  (* num num))
```

- invoke cider
```
C-c M-j
```

or 

```
M-x cider-jack-in
```

- compile

```
C-c M-k
```

- switch to `cider-repl localhost` buffer
- change namespace to `sicp.ch1` 
```
(ns sicp.ch1)
```
- run it
```
(square 2)
```

[screenshot](https://goo.gl/photos/Y7PnVpg3raHVe1kc7)
