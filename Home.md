# Getting the build
* [Google Play: Firefox Lite](https://play.google.com/store/apps/details?id=org.mozilla.rocket)
* [Download APKs](https://github.com/mozilla-tw/Rocket/releases)
# Release Schedule 2018
## April ~ July   
| Release  | Sprint starts | String freeze (PR to l10n) | L10n Due |Code freeze & RC | Submission to open beta | Production | Sprint backlog |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |------------- | 
| 2.1  | April 18 | April 30  | May 7 | ~~May 8~~ May17| ~~May 11~~  May18| ~~May 15~~ ~~May21~~| [backlog](https://github.com/mozilla-tw/Rocket/milestone/24) |
| 2.2  | ~~May16~~ May22 | ~~May22~~ May25  | ~~May28~~  June1 | ~~May29~~ June4 | ~~June1~~ June6| ~~June5~~ June8  | [backlog](https://github.com/mozilla-tw/Rocket/milestone/26)  |
| 2.3  | ~~June6~~ June11| June22  | June28  | June29  | ~~July4~~ July5  | ~~July6~~ July9 | [backlog](https://github.com/mozilla-tw/Rocket/milestone/27)  |
| 2.4  | July9 | July13  | ~~July19~~ July24  | ~~July20~~ July24  | ~~July25~~ internal only  | ~~July27~~ internal only  | [backlog](https://github.com/mozilla-tw/Rocket/milestone/29)  |
## August ~ December   
| Sprint  | Release  | Begin | String freeze | L10n Due | RC | Open beta | Production | Sprint backlog |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |------------- |------------- |
| Annapurna | 3.0 | July30 | Aug2  | Aug8  | Aug9  | Aug10  | ~Aug13~ Aug14  | [backlog](https://github.com/mozilla-tw/Rocket/milestone/31) |
| Banderpunch | 3.1  | Aug13 | Aug16  | Aug22  | Aug23  | ~Aug24~ Aug28 | ~Aug27~ Aug30  | [backlog](https://github.com/mozilla-tw/Rocket/milestone/30) |
| Canlaon | 3.2  | Aug27 | Aug30  | Sep5  | Sep6  | ~Sep7~Sep19 | ~Sep10~Sep21  | [backlog](https://github.com/mozilla-tw/Rocket/milestone/32)|
| Dena | 3.3  | Sep10 | Sep13  | Sep19  | Sep20  | ~Sep21~Sep27 | ~Sep24~Oct1  | [backlog](https://github.com/mozilla-tw/Rocket/milestone/34) |
| Everest | 3.4  | ~Sep24~Sep25 | Sep27  | Oct3  | Oct4  | Oct5 | ~Oct8~ Oct10 (3.4.1) | [backlog](https://github.com/mozilla-tw/Rocket/milestone/35) |
| Fuji-san | 3.5  | Oct8 | Oct11  | Oct17  | Oct18  | internal | internal | [backlog](https://github.com/mozilla-tw/Rocket/milestone/36) |
| Gede | Lite 1.0  | Oct22 | NA  | Oct23  | Oct26  | internal | Nov1 | [backlog](https://github.com/mozilla-tw/Rocket/milestone/37) |
| Hallasan | Lite 1.0.1  | Oct29 | Nov1  | Nov7 | Nov8  | ~Nov9~Nov16 | ~Nov12~won't ship | [backlog](https://github.com/mozilla-tw/Rocket/milestone/38) |
| Isarog | Lite 1.0.2/1.0.3  | Nov12 | Nov15  | Nov21 | Nov22  | v1.0.2 on Nov23; v1.0.3 on Nov28 | ~Nov26~ v1.0.3 Dec5(halted on Dec8)| [backlog](https://github.com/mozilla-tw/Rocket/milestone/39) |
| Jampayang | 1.0.4  | Nov26 | Dec6  | Dec12 | Dec13  | !Dec14~Dec18 | ~Dec17~ | [backlog](https://github.com/mozilla-tw/Rocket/milestone/40) |
| K2 | TBD  | Dec17 | De20  | Dec26 | Dec27  | Dec28 | Dec31 | [backlog](https://github.com/mozilla-tw/Rocket/milestone/41) |

Note: date/time is by UTC+8 EOD
# Triage criteria
## Definition of severity
### S1 
* Key features (or 1st + 2nd level menu features) not  `working as intended
* Regression from user point of view (Definition of “Regression” is as below)
* Crashes (repro. rate/impacted user # will be considered during Priority discussion)
* 5% key performance drop (per current metrics: Cold App Launch time + Web Page Loading)

** What is a regression? Basically, if a functionality worked in a previously released version of software stopped working or is working differently and this difference is not a documented change, it’s a regression.  We don’t take what caused the regression and/or what platform the software was deployed on into consideration when we decide if a bug is a regression. The cause of regression (e.g., code changes) is irrelevant when we discuss how to fix the regression (or not).  

### S2
* 3rd and beyond level menu features not working as intended
* Major visual impact

### S3
* Minor visual impact



### Release blocker: P1 (not necessary S1) will be blockers by default, as a general guideline

# Reporting issues
## Bug template
* Steps to reproduce
* Actual Result (incl. Video or screenshot)
* Expected Result (incl. Video or screenshot)
* Reproduction rate, IsIt Regression?
* Rocket version, Device name
* Android/WebView version
* Additional info: for instance, 3rd party app's behavior on the same website

## Reporting security bugs
This github repo is public so for security bug please go file on [bugzilla](https://bugzilla.mozilla.org/enter_bug.cgi?product=Emerging%20Markets). 

Choose product "Emerging Markets" and component "Security: Rocket".
