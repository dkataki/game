#Homebrew Python does not include Tkinter by default.
brew install python-tk

#Then link Tk:

export PATH="/usr/local/opt/tcl-tk/bin:$PATH"
export LDFLAGS="-L/usr/local/opt/tcl-tk/lib"
export CPPFLAGS="-I/usr/local/opt/tcl-tk/include"

#TEST 

python3 -m tkinter


