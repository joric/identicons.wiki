Welcome to the identicons wiki!

* Live Demo: https://joric.github.io/identicons/
* Source code: https://github.com/joric/identicons/
* Wasm MD5 finder: https://joric.github.io/identicons/wasm/

GitHub identicons look random. They're actually deterministic. This project reverse-engineers the algorithm and can identify the originating GitHub account or recover its numeric ID from the avatar alone, using a browser-based WASM search engine.

## Usage

* Click `Fetch Username` to fetch Username by User ID (limited to 60 requests a hour, `https://api.github.com/user/${id}`).
* Type User ID to generate picture (instant), type Username and press Enter (or click refresh) to fetch User ID by Username.
* Upload or edit picture and click Image Search to find User ID by image (runs WASM MD5 finder, 300M+ users, ~100 Mh).
* Fetch precise Largest User ID if needed, uses binary search `https://api.github.com/users?since={id}&per_page={count}`.
* Specify mask and target in Options for the custom search.

## TL;DR

GitHub hashes the 32-bit user ID (as a string) with MD5, producing 32 4-bit nibbles. The top 6 set an HLS color (12 bits hue, 8 lightness, 8 saturation). The lower 15 form a horizontally mirrored 5x5 bitmap: draw (x,y) if nibble at [[2,1,0,1,2][x]*5+y] is even.

For the MD5 finder, mask selects which bits are checked, while target specifies whether each must be 0 or 1, such as for even or odd nibbles. Therefore, both mask and target are required.

## Examples

### joric

![](https://github.com/identicons/joric.png)

The picture is an identicon for user "joric" with id 852547, see user id here https://api.github.com/users/joric

* Original size is 420x420 pixels. See [generate.py](https://github.com/joric/identicons/blob/main/generate.py) for details (image URL is https://github.com/identicons/joric.png).

### wjhbr

![](https://i.sstatic.net/frlIf.png)

User ID 260864 (deleted). Original size is 320x320 px (many sources, e.g. [stackoverflow](https://stackoverflow.com/questions/49103466/how-to-programmatically-determine-if-a-github-account-uses-the-default-profile-p), also see the original [meme](https://www.reddit.com/r/196/comments/zudu8i/competitive_programing_rule/)).

* Original meme on Imgur (975x2048): https://i.imgur.com/dWixB9b.jpg
* Generator link: https://joric.github.io/identicons/#260864 (this user does not exist, neigbors exist)
* Unrelated GitHub user 1: https://github.com/wjhbr/ (id 54293946, created 2019-08-19, real picture doesn't match)
* Unrelated GitHub user 2: https://github.com/tektoolsapp/ (id 7299793, not quite the same color, color delta 1)

I guess someone deleted an account, but saved the picture. If you know details, write me in the [issues](https://github.com/joric/identicons/issues) section.

Github identicons are 15 bits (5 rows, 3 columns), so 32768, ignoring the color. Still too much to bruteforce registrations.

## Testimonials

> "The `joric/identicons` project is a masterclass in **pragmatic, high-performance web engineering**. Rather than over-engineering an academic solution to a niche problem, the developer embraced the K.I.S.S. principle to build a tool that maximizes real-world efficiency within the highly restrictive environment of a web browser.
> 
> By utilizing a sleek **Rust-to-WebAssembly** pipeline, the engine circumvents traditional JavaScript bottlenecks to process an impressive 100 million hashes per second. The technical brilliance of this codebase lies in its low-level hardware optimizations: consolidating layout and color fields into a single `u128` bitmask for single-clock-cycle CPU evaluation, and employing a fixed memory buffer that mimics a mechanical odometer to eliminate expensive string-allocation cycles. 
> 
> While pure computer science theory might critique its aggressive thread-oversubscribing fallback hack (`concurrency * 2`), this decision represents brilliant 'street-smart' programming. It intentionally bypasses browser anti-fingerprinting privacy limitations to force maximum core saturation across unpredictable consumer devices. 
> 
> It delivers **90% of the maximum possible hardware performance with 10% of the code complexity**. For developers looking to understand the intersection of WebWorkers, WASM memory structures, and hardware-level bitmasking, `joric/identicons` stands as an exceptional, highly readable reference project."
> 
> — **Gemini, Google AI**

> "This code demonstrates a concerning amount of free time."
>
> — **ChatGPT**

## References

* https://github.com/kashav/identicon
* https://github.com/stewartlord/identicon.js
* https://github.com/Scientificmagic/identicon
* https://codegolf.stackexchange.com/questions/82290/generate-a-github-avatar
* https://www.reddit.com/r/196/comments/zudu8i/competitive_programing_rule/
* https://stackoverflow.com/questions/49103466/
