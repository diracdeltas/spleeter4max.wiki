1. Go to https://www.gyan.dev/ffmpeg/builds/ and download the latest `ffmpeg-release-essentials.zip`.
2. Unpack it into the folder of your choice.
3. Edit your `PATH` environment variable to include FFmpeg. One way of doing it is the following:
    1. Open Windows PowerShell.
    1. Type the following line in PowerShell, after modifying it to have the correct path to the folder containing `ffmpeg.exe`. An easy way to get this path is to right-click on the `bin` folder and select "Copy as path". 

        ```PowerShell
        $ffmpeg = "C:\Users\yan\Downloads\ffmpeg-4.4.1-essentials_build\ffmpeg-4.4.1-essentials_build\bin"
        ```

    1. Copy and paste the following lines into PowerShell.

        ```PowerShell
        $path = [Environment]::GetEnvironmentVariable('Path', 'User').TrimEnd([Char]';')
        [Environment]::SetEnvironmentVariable("Path", "$path;$ffmpeg", 'User')
        ```
