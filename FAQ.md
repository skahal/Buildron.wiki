#FAQ
## Can Buildron show only builds from a view using Hudson or Jenkins?
Yes, it can. In the "Hudson/Jenkins IP" field just type more "/view/viewName" (case sensitive). So, for example, if your server has a IP 127.0.0.1 and you want to see just builds from a view named "Infrastructure", then your IP field will be: 127.0.0.1/view/Infrastructure.

## How can I change Buildron resolution, fullscreen and windowed?
If you aren't seeing the "Buildron Configuration" dialog window in the app initialization, just press "option" key on MAc or "shift" key on Windows in the initialization to see the window again.

## How can I configure Buildron to auto start and connect to CI server?
For users who has a dedicate machine to run Buildron and want to automate the machine wake up and shutdown we have implemented the "autostart" argument.To use it, just call Buildron with this argument and it will try to auto start and connect to CI server. 

On Mac:
 
```shell
open Buildron.app --args autostart
```

On Windows:

```shell
Buildron.exe autostart
```

If you want to auto start your Windows PC you can configure the auto start time on BIOS and active the autologon on Windows:

## How can I suggest a feature for Buildron/Buildron RC?
We'd love to hear you. Please, fork it our open a issue.

## How can I get Buildron working with TeamCity?
* Download Buildron
* Open it (Mac: Buildron.app | Windows: Buildron.exe)
* In "Buildron Configuration" screen, select the resolution and click in "Play!"
* In the next screen type the follow informations:
* TeamCity IP: your TeamCity server IP
* UserName: a TeamCity's ADMIN username
* Password: a TeamCity's ADMIN password
* Start it (click on arrow image).
* Enjoy it! ;)

## What are the machine requirements to run Buildron? 
* A real graphic card installed on machine
* DirectX or OpenGL

## What do the robots and icons represent ?
Each robots represents an user who committed changes last for a particular build. 
The icon is the avatar from http://www.gravatar.com. To use it, just configure your e-mail on CI server user profile and link the e-mail with your Gravatar account. 
Gravatar and Buildron use cache, so, it take a while to icon be updated.

## Why Buildron is showing just one robot (user) and "?" avatar when connected to TeamCity? 
It's looks like your usernames in the TeamCity are not the same that in your VCS.
Take a look on user administration page at TeamCity and map the VCS's usernames on section "Version Control Username Settings". 

More info at [Managing Version Control Username Settings](http://web.archive.org/web/20151119043817/http://confluence.jetbrains.net/display/TCD7/Managing+your+User+Account#ManagingyourUserAccount-ManagingVersionControlUsernameSettings)