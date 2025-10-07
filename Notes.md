# Reesie Notes:

## Sunday, October 5th
### Working in ReactNative
	- Higher technical debt
	- Means could crash both easier
	- Builds for both Apple and Android at the same time
		- Android Studio
	- Phone emulator on computer or your phone if you connect with
    

### What tasks do we need to be built out?
- Who will do what?
- Sean will be doing scoring system stuff
- Reesie will come up with some graphic ideas
- Reesie can create some graphics. What do we want them to look like? What is the vibe of this app?
- PNG graphics
- Sky will do one code a week?
- Lea will help with graphics?
- How do we distribute tasks and track workflow?
    
### Workflow
- GitHub
- Microsoft Teams
- Rank tasks based on priority

### Questions
- What should the game be???
- What are the games and what do they look like

###  Features
 Sky wants
- Hold pitch
- Play pitch
- Little level type graphic that shows you where you are
- Feedback
- Intervals
	- Level one: Plays both and then you sing back
	- Level two: Only plays the first note and then you sing the second
	- Level three: sing 3 two intervals (do, me, sol)
	- Level four: Level three, but it plays only the starting note
	- Level five: harder and less common intervals
- Sequences  

Lea wants
- Daily little note you get and after 7 days it plays a little song for you and you can sing the song in a game
- Big achievements  

Sean wants
- Rhythm exercise
- Note duration for breath control  

Reesie wants
- Harmony training - acapella with user singing one of the parts
- Cute little guys and you can click them and adjust volume
- As soon as you log in and create a profile it measures your “ideal” range and vocal part. You can update this is the settings bar at any time
- Sing to a song - prob have to use short open source songs and ones we write
- Songwriters Corner (way in the future)
	- Cute little decorated folders where you can add lyrics, tabs, and a series of recordings, then a really basic audio editor where you can put the recordings together to get the song. Maybe it has auto lyric capabilities from listening to the song? Like I mean transcription?
- Maybe a tool that is like here is my word can you thesaurus it or give me words that rhyme?
- Would be so cool if you sing the song and it will tell you the key it’s in and a sort of basic transcription of what the notes are and then you can port it into the sing a song game and practice singing your own song
- Train vocal runs
- Tough TikTok and additional vocal runs and slow down and teach people how to do
- Safety warnings
- Mandatory safety training right before or after you find your range
- Tips page for different types of singing and general singing tips
- Just sing scales and all different types of scales
- If there is a little fox man for the mascot maybe you earn outfits for him by accomplishing tasks (brumhilda outfit, ect) 
- Could be a method to earn money through microtransactions

### As far as monetizing goes, do we want it to be like duolingo?
- Subscribe and get unlimited training hours?
- Different subscription tiers?
- Have a set free amount every day and once you go past that you have to pay?
- Do we want to monetize it?
- Have ads?
- Pay for the ability to go ad free?
- I hate capitalism, but to keep it running will take some amount of money at some point.
- Can we get around the pesky cyber security for payment problems by only accepting payment through a platform like google pay, app store, ect?

- That way we don’t retain any of the users actual payment info and don’t need to be concerned about a breach.

# Sky Notes:
A voice training [[programs]] idea

## TODO:

### Meeting with Sean and Reesie
- Reesie make a github. 
- [ ] each activity should be scored seperately. 
- [ ] Make linear, NOT LOGARITHMIC
- [ ] PLAY THE SOUND
- [ ] Change graphic to be a level or something else? 
	- [ ] What different Animation/GUI 
	- [ ] Reesie will brainstorm 
- [ ] User feedback sxcreen
	- [ ] Tips on pitch
	- [ ] tips on physiological improvement
- [ ] Score system:
	- [ ] How is it scored? 
		- [ ] Points/percentage
			- [ ] A series of tolerances
			- [ ] A series of benchmarks. 
				- [ ] 4/5 seconds is 80%
				- [ ] PLUS the 60% pitch accuracy 
					- [ ] Which is itself a sum of each slice accuracy. 
				- [ ] === 70%  ac
		- [ ] use scores to give feedback
		- [ ] keep the user engaged 
		- [ ] Elo/ranking 
		- [ ] What motivates you
		- [ ] Achievements. 
	- [ ] 7day streak
		- [ ] Fun melody play after you get all the notes.
- [ ] How can the app understand the different types of singing/the different tones/airflow/physiological changes

---
- [ ] local device storage
	- [ ] profile
		- [x] load profile on open ✅ 2025-08-26
			- [x] handle if no profile set ✅ 2025-08-26
		- [x] set profile from settings ✅ 2025-08-26
		- [x] set "Range" in the API from profile. ✅ 2025-08-26
		- [x] name ✅ 2025-08-25
		- [x] vocal range ✅ 2025-08-25
		- [ ] scores/stats
- [ ] range determination activity

---
- [x] Language / Design architecture choices ✅ 2025-08-13
	- [x] React native ✅ 2025-08-13
	- [x] npm/npx ✅ 2025-08-13
	- [x] jsx ✅ 2025-08-13
- [x] new project ✅ 2025-08-13
- [x] git repo ✅ 2025-08-13
- [x] testing workflow on phone ✅ 2025-08-13


---
### Features:
1. Daily exercise
	- hit the pitch
	- identify the pitch
	- flat vs sharp?
	- interval training
2. Upload a song/melody.
	- How does it know the melody?

For now, just build a tuner app! :)


<hr>

>[!block]
> Info:
> Is CN=Sky Vercauteren, OU=Self, O=Self, L=Fort Collins, ST=Colorado, C=US correct?
  \[no]:  yes
Generating 2,048 bit RSA key pair and self-signed certificate (SHA384withRSA) with a validity of 10,000 days
> for: CN=Sky Vercauteren, OU=Self, O=Self, L=Fort Collins, ST=Colorado, C=US
\[Storing my-upload-key.keystore]
> PASSWORD: 
> Schuyler112

## Build SDK
```
npx react-native build-android --mode=release
```
Copy the APK from E:/Programs/Voxxy/android/build/outputs/apk/release to the device using chrome, or phonelink

Find the file on the device and install locally
## Configure phone development:
---
Ok so emulation doesnt work because ARM
Usb debugging doesnt work because adb server and ARM

So wireless debugging:
On the phone:
- Connect to same wifi as laptop
- Developer settings>enable wireless debugging
- Click: wireless debugging.
- Click pair with code:

On laptop
```
cd C:\Users\yoayo\AppData\Local\Android\Sdk
```
Then:
> adb pair \<ip>:\<port> as listed on the phone. 
> ...
> \<code from device>

Then:
>adb connect\<ip>:\<port> as listed in wifi debugging (different then pair port.)
### Now we can run the app:
```
e:
cd programs/voxxy
npx react-native run-android
```

<hr>



<hr>

### Current Activities:

- Pitch match
- Intervals
- sequences