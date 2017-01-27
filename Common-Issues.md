We're glad you've decided to use one of our themes! This wiki will provide some fixes to known issues we've covered in the past.

### Recurrent issues ###

**1) The window shadow looks out of place**

![frame-not-working](https://cloud.githubusercontent.com/assets/13278733/15990071/c6cb7ace-3089-11e6-9134-2dcd978d93f3.png)
Affected platforms (to date) : 
- Xfce
- Gnome 3

`Fix`

Open gtk-contained.css (found in the theme folder/gtk-3.0 **OR** gtk-3.20) and search for `decoration {`
then, replace `box-shadow: 0 3px etc...` with `box-shadow: none;`. Do the same for the `decoration:backdrop` and `decoration:(inactive)` nodes.

**2) The theme looks broken**

![gtk-3.20-needed](https://cloud.githubusercontent.com/assets/8463904/14763948/7cbb38e4-09fa-11e6-932e-30c02f9156b9.png)
Affected platforms (to date) : 
- Gnome 3

`Fix`

We include a version for gtk-3.20, but all too often it refuses to read it as it should. In that case, open the theme folder, delete the `gtk-3.0` directory and rename the `gtk-3.20` directory to `gtk-3.0`. Then log out and back in and all should work smoothly.

**3) You get a huge USB icon in Files**

![bad-icon-set](https://cloud.githubusercontent.com/assets/11256228/15288956/6221661e-1b77-11e6-88da-cc923870b8c8.png)

Affected platforms (to date) : 
- All supported platforms

`Fix`

This wrong-sized icon was only included for testing purposes and pushed without knowing it was greatly used by Nautilus (We use Cinnamon for testing), so we didn't know about the issue until some benevolent user notified us of the bug. This issue has been dealt with in the latest icon pack release (0.4.2)

**4) Sidebar items look disorganized**

![gtk-3.18](https://cloud.githubusercontent.com/assets/17055240/13204623/d21a7a06-d8aa-11e5-9273-7f1530cd3623.png)

Affected platforms (to date) : 
- Gnome 3
- Unity

`Fix`

If you get this bug, you are running an outdated version of our theme, since this issue has been fixed a long time ago. Please get the latest release from [our releases page](https://github.com/Elbullazul/Windows-10/releases).

**5) Cinnamon looks strange with wrong menus**

![cinnamon-3.20](https://cloud.githubusercontent.com/assets/6083371/20582421/178e5214-b1af-11e6-8342-84b0d2035900.png)

Affected platforms
- Cinnamon 3.2 or higher

`Fix`

You're running an outdated version of the theme. Get the latest, with support for Cinnamon 3.2

**6) Bug with Xfce panel color**

![xfce-panel](https://cloud.githubusercontent.com/assets/15310985/18445640/882d631c-78ec-11e6-9e9c-a81d62b6445e.png)

Affected platforms
- Xfce4

`Fix`

Install newer available version. Xfce is migrating to Gtk3 and this bug is a result of the mix of Gtk2/3 in the newer builds.