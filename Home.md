Welcome to the avatars wiki!

* Live Demo: https://joric.github.io/identicons/
* Source code: https://github.com/joric/identicons/
* Wasm MD5 finder: https://joric.github.io/identicons/wasm/ 

## TL;DR

GitHub hashes the 32-bit user ID (as a string) with MD5, producing 32 4-bit nibbles. The top 6 set an HLS color (12 bits hue, 8 lightness, 8 saturation). The lower 15 form a horizontally mirrored 5x5 bitmap: draw (x,y) if nibble at [[2,1,0,1,2][x]*5+y] is even.

## Usage

* Click `Get Name` to fetch User Name by User ID (limited to 60 requests per hour, `https://api.github.com/user/${id}`).
* Type User ID to generate picture (free), or type User Name and click `Get User ID` to fetch User ID by User Name (limited).
* Click on the picture to upload new picture and find user id by image (free, uses WASM MD5 finder, 300M users, ~100 Mh).

## Examples

### joric

![](https://github.com/identicons/joric.png)

The picture is an identicon for user "joric" with id 852547, see user id here https://api.github.com/users/joric

* Original size is 420x420 pixels. See [generate.py](https://github.com/joric/identicons/blob/main/generate.py) for details (image URL is https://github.com/identicons/joric.png).

### wjhbr

![](https://i.sstatic.net/frlIf.png)

User ID 260864. Original size is 320x320 pixels (there are many sources, e.g. [stackoverflow](https://stackoverflow.com/questions/49103466/how-to-programmatically-determine-if-a-github-account-uses-the-default-profile-p), also see the original [meme](https://www.reddit.com/r/196/comments/zudu8i/competitive_programing_rule/)).

* Original meme on Imgur (975x2048): https://i.imgur.com/dWixB9b.jpg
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
