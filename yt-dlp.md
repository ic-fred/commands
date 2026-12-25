# yt-dlp

## Thread: Download a private shared video from YouTube

### Prompt
Is possible to download a private video from YouTube shared with me using yt-dlp through the command line interface?

### Gemini AI mode response
Yes, it can sometimes work with yt-dlp if your Google account is explicitly allowed to view the video and you pass your authenticated browser session—though it's hit-or-miss and YouTube's restrictions frequently block it. Check the yt-dlp GitHub repository for current extractor notes and dependencies. [1] (https://www.reddit.com/r/software/comments/1h6sbld/can_i_download_a_private_youtube_video_i_do_have/), [2] (https://github.com/yt-dlp/yt-dlp)

How to try it in the CLI

1. Confirm you can play the video in a browser while signed into the exact account it was shared with.
2. Close that browser window so profile/cookie databases aren't locked (a common fix mentioned in community troubleshooting).
3. Pass cookies from your browser when running yt-dlp:bash
yt-dlp --cookies-from-browser BROWSER "https://youtube.com"
Use code with caution.
(Replace BROWSER with your browser name, such as chrome, firefox, or safari.) [1] (https://www.reddit.com/r/software/comments/1h6sbld/can_i_download_a_private_youtube_video_i_do_have/)

Why it often fails (and what to expect)

• Mixed real-world results: In a Reddit r/software thread, commenters had mixed opinions: one user confirmed --cookies-from-browser worked for them, while others disputed it—arguing only the uploader can download private videos or reporting private-content errors even after passing credentials.
• Account/session mismatches: If your browser has multiple Google profiles or rotated auth tokens, cookie extraction may still fail.
• Terms & permissions: Only download material you have permission to keep offline, and avoid re-uploading or distributing shared private videos. [1] (https://korben.info/en/download-youtube-videos-complete-guide.html), [2] (https://www.reddit.com/r/software/comments/1h6sbld/can_i_download_a_private_youtube_video_i_do_have/)
If CLI cookie auth keeps failing, asking the uploader for a direct file transfer (or checking if the video is actually unlisted rather than private) is usually more reliable.
If you want to troubleshoot further, share:
• Your OS and browser (e.g., macOS with Safari/Chrome, Linux with Firefox)
• The exact error message from yt-dlp -vU
That will help pinpoint whether it's a cookie/auth issue or a YouTube access block.

### Prompt
- My OS is a Debian 13 Trixie using Chromium as my main browser
- Here is the exact error message:
```
(yt-dlp) xuser@debian:~$ yt-dlp --cookies-from-browser chromium "https://www.youtube.com/watch?v=Wh8Q_uccl-g"
Extracting cookies from chromium
Extracted 138 cookies from chromium
[youtube] Extracting URL: https://www.youtube.com/watch?v=Wh8Q_uccl-g
[youtube] Wh8Q_uccl-g: Downloading webpage
[youtube] Wh8Q_uccl-g: Downloading tv downgraded client config
[youtube] Wh8Q_uccl-g: Downloading player e03ac44d-tcl
[youtube] Wh8Q_uccl-g: Downloading tv downgraded player API JSON
WARNING: [youtube] Wh8Q_uccl-g: n challenge solving failed: Some (or all) formats may be missing. Ensure you have a supported JavaScript runtime and challenge solver script distribution installed. Review any warnings presented before this message. For more details, refer to  https://github.com/yt-dlp/yt-dlp/wiki/EJS
WARNING: Only images are available for download. use --list-formats to see them
ERROR: [youtube] Wh8Q_uccl-g: Requested format is not available. Use --list-formats for a list of available formats
```

### Gemini AI mode response
To fix this error on Debian 13, install Deno and update yt-dlp with the default dependency group inside your (yt-dlp) virtual environment. [1] (https://github.com/yt-dlp/yt-dlp/wiki/EJS)
YouTube requires yt-dlp to run external JavaScript challenge solver scripts (yt-dlp-ejs) using a supported JavaScript runtime. Because you are running yt-dlp inside a Python virtual environment ((yt-dlp)), your setup is missing the JS runtime and/or the companion solver scripts. [1] (https://github.com/yt-dlp/yt-dlp/wiki/EJS)

Step 1: Install Deno (Recommended JS Runtime)

yt-dlp enables Deno by default without extra flags, and it safely runs scripts with restricted permissions. [1] (https://github.com/yt-dlp/yt-dlp/wiki/EJS)
1. Install Deno via its official installer script (or check if deno is in Debian 13's apt repositories, ensuring it is version 2.3.0 or newer):bash
curl -fsSL https://deno.land | sh
Use code with caution.
2. Follow the terminal prompt to add Deno to your PATH (usually in ~/.bashrc), then reload your shell:bash
source ~/.bashrc
Use code with caution.
3. Verify it is installed and meets the minimum version requirement (>= 2.3.0): [1] (https://github.com/yt-dlp/yt-dlp/wiki/EJS)
bash
deno --version
Use code with caution.
(Alternatively, if you already have Node.js >= 22.0.0 installed on Debian, you can skip Deno and pass --js-runtimes node to yt-dlp.) [1] (https://github.com/yt-dlp/yt-dlp/wiki/EJS)

Step 2: Install the EJS Challenge Solver Scripts

Since you installed yt-dlp via pip in a virtual environment, you need to install yt-dlp with its [default] extras so it includes the yt-dlp-ejs package: [1] (https://github.com/yt-dlp/yt-dlp/wiki/EJS)
1. Make sure your (yt-dlp) virtual environment is active, then run:bash
pip install -U "yt-dlp[default]"
Use code with caution.
(Note: Keep yt-dlp and yt-dlp-ejs updated together using this exact command whenever YouTube breaks downloads again.) [1] (https://github.com/yt-dlp/yt-dlp/wiki/EJS)

Step 3: Test Your Download

Once Deno is in your PATH and yt-dlp[default] is updated, run your original command again: [1] (https://github.com/yt-dlp/yt-dlp/wiki/EJS)
bash
yt-dlp --cookies-from-browser chromium "https://www.youtube.com/watch?v=Wh8Q_uccl-g"
Use code with caution.
If you run into any issues, let me know:
• Whether you prefer using an existing runtime (like Node.js) instead of installing Deno
• If you'd like help setting up a permanent yt-dlp config file so you don't have to type flags like --cookies-from-browser chromium every time

