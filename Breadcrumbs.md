# Breadcrumbs

## The Challenge
> Every trail has a beginning. This one starts here: [https://gist.github.com/garvk07/3f9c505068c011e0fd6abd9ddf56aecb](https://gist.github.com/garvk07/3f9c505068c011e0fd6abd9ddf56aecb) Follow the breadcrumbs. The flag is at the end. By Garv (@GarvK07 on discord)

This challenge was basically a treasure hunt across GitHub Gists. The main challenge was to identify various kinds of basic encryptions like base64, hexadecimal, ROT13 and plain decoys and move from one github page to another, ultimately giving away the flag.

## Procedure

**Step 1**
I opened the first gist link ([https://gist.github.com/garvk07/3f9c505068c011e0fd6abd9ddf56aecb](https://gist.github.com/garvk07/3f9c505068c011e0fd6abd9ddf56aecb)). There was a weird string of text there. Because of how it was formatted, my first guess was to try to base64 decode it.
I dropped the text into an online Base64 decoder and it gave me a URL to a second GitHub gist ([https://gist.github.com/garvk07/ba406460f2e932b5496ca25977be25be](https://gist.github.com/garvk07/ba406460f2e932b5496ca25977be25be)).

**Step 2**
The second link had a riddle and another GitHub link pointing to a third gist ([https://gist.github.com/garvk07/963e70be662ea81e96e4e63553038d1a](https://gist.github.com/garvk07/963e70be662ea81e96e4e63553038d1a)). I read the riddle but I felt it was decoy text since the link was already given. So, I decided to follow the link and come back to the riddle if the link leads to a dead-end. 

**Step 3**
The third page had a Python script and a long string of hexadecimal characters. 
Again, I felt that I should just ignore the python script since it did not exactly make much sense and first decode the hexadecimal string.
So, I took the hex string and pasted it into an online Hex-to-Text converter and got another github link ([https://gist.github.com/garvk07/5d5ef859f530c3d593a4a3c7580d2f29](https://gist.github.com/garvk07/5d5ef859f530c3d593a4a3c7580d2f29)).

**Step 4**
The final link brought me to a page with a string that looked exactly like the flag format, but the letters were totally scrambled (hgsynt{s0yy0j1at_gu3_pe4jy_ge41y}). I could see that the initial letters, which should have been utflag were all moved by same number of rotations. So I rotated each digit 13 times to get the flag.

## Flag
utflag{f0ll0w1ng_th3_cr4wl_tr41l}