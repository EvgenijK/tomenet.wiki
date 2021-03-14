General installation guide from the TomeNET Guide:  
https://tomenet.eu/guide.php?chapter=2.1

Another installation guide by Mikaelh:  
https://muuttuja.org/tomenet/installation-linux.php

Sound support for cross-compiling with MinGW on Linux(by Mikerlh):  
https://muuttuja.org/tomenet/howto-install-sdl.txt  
I had to build iconv for my compiler (i686-w64-mingw32) to build SDL_mixer  
https://www.gnu.org/software/libiconv/  
And add `--disable-sdltest` flag to succsessufully build SDL_mixer.  


Compiled server for Windows by tokariew:  
https://www.tomenet.eu/phpBB3/viewtopic.php?f=15&t=586

Also you need regex lib for your compiler. I use i686-w64-mingw32(for cross-compiling) and compiled pcre2 for regex support.  
https://www.pcre.org/  
I had to create symlink for regex.h on pcre2posix.h in my /usr/i686-w64-mingw32/include directory.


