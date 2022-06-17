
***
## Installing FFmpeg
### Windows OS
Go to the official website.
[FFmpeg](https://www.ffmpeg.org/download.html)

For this part we will use **Windows**

![image](https://user-images.githubusercontent.com/107706059/174398338-79f41f35-dcf6-4484-94c9-06b3f7d1d76b.png)

Select `Windows builds from gyan.dev`

![image](https://user-images.githubusercontent.com/107706059/174398494-c23451e7-a09e-42d9-a801-bf6bf4614b44.png)

Select **ffmpeg-git-full.7z** or go to this [link](https://www.gyan.dev/ffmpeg/builds/ffmpeg-git-full.7z)

![image](https://user-images.githubusercontent.com/107706059/174398715-b76a92b4-51bb-4c69-b056-1c00b297d387.png)

Now, we have a .7z installed, we have to extract it somewhere easy to follow. For me i will add it to **`C:\`**
Rename it to **'ffmpeg'** for more readability. 

The result will be **"C:\ffmpeg"**

Now we have to add a system environment variables, Trust me it's not hard.
1. Press `Windows + S`
2. Search for **system variables**
3. Click `Edit the system environment variables`
4. Click the `Environment variables` button in the bottom-right area of the window

![image](https://user-images.githubusercontent.com/107706059/174399743-eb1d3fb6-4c15-49da-9cf6-40c19f14bbe7.png)

5. Double click or click edit on **"Path"** variable. A new and last window will appear.

![image](https://user-images.githubusercontent.com/107706059/174400292-d365ad9c-90bd-4532-a360-0bc3dcbdd223.png)

6. Click new and add the path from **"ffmpeg/bin"** folder to the path in my case is `C:\ffmpeg\bin`, once finished click **ok**. And click **ok** again

![image](https://user-images.githubusercontent.com/107706059/174400514-cea36d09-7e25-4d2c-aeba-a3adffa05d14.png)

Remember that you need to add the `/bin` folder!! So the path is `C:\ffmpeg\bin` as show above!
***
