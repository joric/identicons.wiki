Welcome to the avatars wiki!

* Live Demo: https://joric.github.io/identicons/
* Source code: https://github.com/joric/identicons/

## TL;DR

GitHub avatars hash the user ID (not username) with MD5 (16 bytes), producing 4-bit nibbles (32 numbers varying from 0 to 15). The top 6 nibbles form an HLS color (12 bits hue, 8 lightness, 8 saturation). The bottom 14 nibbles determine a 5x5 mirrored pattern: a square at (x,y) is drawn if the nibble at position `[2,1,0,1,2][x] * 5 + y` is even. This way we get 15 bits for the bitmap (32768 possible bitmaps) and 24 bits for the color (28-bit HLS scaled down to RGB), so 39 bits of entropy total, about 5 billion avatars.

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
