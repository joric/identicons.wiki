Welcome to the avatars wiki!

* Live Demo: https://joric.github.io/identicons/
* Source code: https://github.com/joric/identicons/

## TL;DR

Github avatars use MD5 hash (16 bytes) of the string representation of the user ID (not username).
Top 6 bytes are used for the HLS color, then For each of the 25 positions in the 5×5 grid, the code looks at a specific hex digit (nibble) from the MD5 hash — specifically the digit at index [2,1,0,1,2][x] * 5 + y - and sets a pixel only if that hex digit is even (0,2,4,6,8,a,c,e).

Code in question: https://github.com/joric/identicons/blob/main/generate.py

## Examples

### joric

![](https://github.com/identicons/joric.png)

The picture is an identicon for user "joric" with id 852547, see user id here https://api.github.com/users/joric

* Original size is 420x420 pixels. See [generate.py](https://github.com/joric/identicons/blob/main/generate.py) for details (image URL is https://github.com/identicons/joric.png).

### wjhbr

<img width="300" height="300" alt="frlIf" src="https://github.com/user-attachments/assets/347e3f2b-6ba6-4beb-80fa-ee4ce30276e5" />

User ID 260864. Original size is 320x320 pixels (there are many sources, e.g. [stackoverflow](https://stackoverflow.com/questions/49103466/how-to-programmatically-determine-if-a-github-account-uses-the-default-profile-p), also see the original [meme](https://www.reddit.com/r/196/comments/zudu8i/competitive_programing_rule/)).

* Generator link: https://joric.github.io/identicons/#260864
* GitHub API link: https://api.github.com/user/260864 (deleted, https://api.github.com/user/260865 exists, 2010-04-30)
* Unrelated GitHub user: https://github.com/wjhbr/ (id 54293946, created 2019-08-19, picture doesn't match)
* Bruteforce script to find picture ID: https://gist.github.com/joric/ecf4c6f3c6fe06bbe2cbfcf60d0f42ab
* Original identicons script: https://github.com/joric/identicons/blob/main/generate.py

I guess someone deleted an account, but saved the picture. If you know details, write me in the [issues](https://github.com/joric/identicons/issues) section.

Github identicons are 15 bits (5 rows, 3 columns), so 32768, ignoring the color. Still too much to bruteforce registrations.

## References

* https://github.com/kashav/identicon
* https://github.com/stewartlord/identicon.js
* https://github.com/Scientificmagic/identicon
* https://codegolf.stackexchange.com/questions/82290/generate-a-github-avatar
* https://www.reddit.com/r/196/comments/zudu8i/competitive_programing_rule/
* https://stackoverflow.com/questions/49103466/how-to-programmatically-determine-if-a-github-account-uses-the-default-profile-p
