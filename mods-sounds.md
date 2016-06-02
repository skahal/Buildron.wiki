# Mods - Sounds

The current version of Buildron has a very basic mods support to modified sounds used by the app. It works like that:

1. There is a folder named "mods\sounds" in same folder of the executable (win/linux) or inside the .app (OS X).
2. When our CI builds each release it copies this folder with classics Buildron sounds.
3. To customize the sounds of your Buildron you can change files inside the subfolder "current".
4. The classic folder has the following files:
 * Canceled.wav - when a build is canceled.
 * Error.wav - when a build has a error.
 * Failed.wav - when a build failed.
 * Queued.wav - when a build is queued.
 * Running.wav - when a build starts to run.
 * RunningCodeAnalysis.wav - when a build is running a code analysis step.
 * RunningDeploy.wav - when a build is running a deploy step.
 * RunningDuplicatesFinder.wav - when a build is running a duplicates finder step.
 * RunningFunctionalTests.wav - when a build is running a functional tests step.
 * RunningUnitTests.wav - when a build is running an unit tests step.
 * Success.wav - - when a build has finish with success.

## Customizing sounds to all build users
If you want to change the sounds to all build users, just replace any of those above sounds with your custom sound file.

## Customizing sounds to specific build users
If you want specific sounds to play when a build is triggered by a specific user, just create a subfolder with same name of username inside the folder "current" and put your sounds inside of it.

Sample:
You have 5 users that trigger builds on your IC and you want to customize the sounds to 2 of them. The usernames of this users are giacomelli and guisepe, your "mods\sounds\current" folder will be like that:

* \current
 * \giacomelli
    * Failed.wav
    * Success.wav
 * \giusepe
    * Failed.wav
    * Queued.wav
 * Canceled.wav
 * Error.wav
 * Failed.wav
 * Queued.wav
 * Running.wav
 * RunningCodeAnalysis.wav
 * RunningDeploy.wav
 * RunningDuplicatesFinder.wav
 * RunningFunctionalTests.wav
 * RunningUnitTests.wav
 * Success.wav

In this configuration when a build of user giacomelli changes to status Failed or Success the specific sounds inside subfolder "giacomell" will be used, when a build of user giusepe changes to status Failed or Queued the specific sounds inside subfolder "giusepe" will be used. Any other status change will use sound files from "current" folder.

## Playing random sounds for a status
If you want to play a random sound to a build status, add files with suffix "_{anything}".

Sample:
You want to play 3 different sounds when a build changes to Failed Status, just add 3 files like that:
* Failed_explosion.wav
* Failed_broke.wav
* Failed_bomb.wav

The suffix can be anything you want, a name to easy identify the sound, a number, etc.
