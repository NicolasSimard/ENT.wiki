# About
The ENT repo contains many number theory experiments. Most of the code is written in the GP scripting language. You can read the [PARI/GP documentation](http://pari.math.u-bordeaux.fr/doc.html) or consult the [PARI/GP refence](http://pari.math.u-bordeaux.fr/dochtml/html.stable/) for more information.

# Step-by-step guide to using the scripts on Windows
As mentioned above, most of the scripts in this repo are written in GP. To use them, one first has to install PARI/GP and then download the code or (better!) use Git and clone the ENT repo. The following instructions should allow you to use the scripts on Windows.

1. ## Install PARI/GP
You can install PARI/GP directly by downloading the *self-installing distributions for windows* [here](http://pari.math.u-bordeaux.fr/download.html).

2. ## Use PARI/GP
At this point, you should have PARI/GP installed on your computer. To use it, you have many choices. You can first execute directly from the start menu (you should find a folder called Pari-x-y-z and an executable called gp in it). Another method  (preferable in some sense, as we will see) is to run it from the command line. To do so, first open a terminal window (press Windows logo key + R and type cmd.exe). Then simply type `"path\to\gp.exe"` (for example on my machine this is `"C:\Program Files (x86)\Pari-2-7-2\gp.exe"`). You should see the exact same output as with the first method. The only difference is that with the first method GP runs in the `"C:\Program Files (x86)\Pari-2-7-2"`, whereas in the second case it runs inside `"C:\Users\nicolas"` (in my case!). This makes a difference when you want to read scripts in gp, since gp will look for scripts inside the directory where it was started. To open a terminal window in a specific directory (for example, the directory in which the scripts are), there are two equivalent techniques:

    1. Navigate using the command line
Using the `cd path\to\file` command, you can navigate to any folder on your system. For example if the command prompt opens in `"C:\Users\nicolas"`, I can reach the folder `"C:\Users\nicolas\GitHub\ENT"` by typing `cd GitHub` and then `cd ENT` or simply `cd GitHub\ENT`.

    2. Open a command prompt directly in a folder
First open the folder in which you want to run the command prompt. Then press SHIFT + right click and choose "open command prompt here".
![Opening command prompt in a specific folder.](https://github.com/NicolasSimard/ENT/blob/master/OpenCmdHere.JPG)

3. ## (Optionnal) Add gp command to Windows path
This step is optional but it simplifies running gp from command prompt. 
