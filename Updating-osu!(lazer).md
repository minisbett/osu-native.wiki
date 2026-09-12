This page describes the process of updating osu-native to target a newer version of osu!(lazer).

### Steps

1. Bump all `ppy.osu.Game.*` nuget packages to the desired version
2. *Update the difficulty and performance attributes structs according to osu!(lazer) classes
3. *Re-generate difficulty and performance calculation unit tests via [this osu-tools branch](https://github.com/minisbett/osu-tools/tree/osu-native-tests) (make sure it uses the same osu!(lazer) version) via the commands found [below](#unit-tests-generation-commands)
4. Run unit tests and confirm all tests pass
5. Compile a binary to generate an MSTAT file, open it with [this sizoscope branch](https://github.com/minisbett/sizoscope/tree/master) and click the "R" in the toolbox to generate a new `osu.Native/ILLink.Substitutions.xml` (copied to clipboard)

*if difficulty and performance calculations changed

### Unit tests generation commands
**osu**
```
// Difficulty
dotnet run -- simulate osu "../../osu-native/osu.Native.Tests/Resources/beatmaps/osu/Kenji Ninuma - DISCOPRINCE (peppy) [Normal].osu"
dotnet run -- simulate osu "../../osu-native/osu.Native.Tests/Resources/beatmaps/osu/Cardboard Box - The Limit Does Not Exist (Omekyu) [lim x - U+221E].osu" -m HD -m HR
dotnet run -- simulate osu "../../osu-native/osu.Native.Tests/Resources/beatmaps/osu/Bridgit Mendler, Adam Hicks, Naomi Scott and Hayley Kiyoko - Determinate (Nightcore & Cut Ver.) (My Angel Ram) [Fearless Rockstar].osu" -m DT
dotnet run -- simulate osu "../../osu-native/osu.Native.Tests/Resources/beatmaps/osu/kradness&Reol - Remote Control (Taeyang) [Max Control!].osu" -m EZ -m FL

// Performance
dotnet run -- simulate osu "../../osu-native/osu.Native.Tests/Resources/beatmaps/osu/Kenji Ninuma - DISCOPRINCE (peppy) [Normal].osu"
dotnet run -- simulate osu "../../osu-native/osu.Native.Tests/Resources/beatmaps/osu/Cardboard Box - The Limit Does Not Exist (Omekyu) [lim x - U+221E].osu" -m EZ -m FL -m CL
dotnet run -- simulate osu "../../osu-native/osu.Native.Tests/Resources/beatmaps/osu/Bridgit Mendler, Adam Hicks, Naomi Scott and Hayley Kiyoko - Determinate (Nightcore & Cut Ver.) (My Angel Ram) [Fearless Rockstar].osu" -m HD -m HR --combo 37 --mehs 32 --goods 97 --misses 25
dotnet run -- simulate osu '../../osu-native/osu.Native.Tests/Resources/beatmaps/osu/kradness&Reol - Remote Control (Taeyang) [Max Control!].osu' -m DT --combo 1774 --misses 4 --goods 30
```
**taiko**
```
// Difficulty
dotnet run -- simulate taiko "../../osu-native/osu.Native.Tests/Resources/beatmaps/osu/Kenji Ninuma - DISCOPRINCE (peppy) [Normal].osu"
dotnet run -- simulate taiko "../../osu-native/osu.Native.Tests/Resources/beatmaps/taiko/Nanamori-chu  Goraku-bu - Happy Time wa Owaranai (eiri-) [Oni].osu"
dotnet run -- simulate taiko "../../osu-native/osu.Native.Tests/Resources/beatmaps/taiko/AliA - Kakurenbo (Santi199) [From Here].osu" -m HD -m DT
dotnet run -- simulate taiko "../../osu-native/osu.Native.Tests/Resources/beatmaps/taiko/The Quick Brown Fox - The Big Black (Blue Dragon) [Ono's Taiko Oni].osu" -m FL -m SR

// Performance
dotnet run -- simulate taiko "../../osu-native/osu.Native.Tests/Resources/beatmaps/osu/Kenji Ninuma - DISCOPRINCE (peppy) [Normal].osu"
dotnet run -- simulate taiko "../../osu-native/osu.Native.Tests/Resources/beatmaps/taiko/Nanamori-chu  Goraku-bu - Happy Time wa Owaranai (eiri-) [Oni].osu" -m DT --combo 697 --misses 4 --goods 12
dotnet run -- simulate taiko "../../osu-native/osu.Native.Tests/Resources/beatmaps/taiko/AliA - Kakurenbo (Santi199) [From Here].osu" --combo 214 --misses 37 --goods 65 -m HD -m EZ
dotnet run -- simulate taiko "../../osu-native/osu.Native.Tests/Resources/beatmaps/taiko/The Quick Brown Fox - The Big Black (Blue Dragon) [Ono's Taiko Oni].osu" -m FL --combo 758 --misses 11
```
**catch**
```
// Difficulty
dotnet run -- simulate catch "../../osu-native/osu.Native.Tests/Resources/beatmaps/osu/Kenji Ninuma - DISCOPRINCE (peppy) [Normal].osu"
dotnet run -- simulate catch "../../osu-native/osu.Native.Tests/Resources/beatmaps/catch/Lite Show Magic (t+pazolite vs C-Show) - Crack Traxxxx (Fatfan Kolek) [Spec's Hi-Speed Overdose].osu"
dotnet run -- simulate catch "../../osu-native/osu.Native.Tests/Resources/beatmaps/catch/Hanatan - Airman ga Taosenai (SOUND HOLIC Ver.) (Natsu) [Zero's Overdose].osu" -m DT -m FF
dotnet run -- simulate catch "../../osu-native/osu.Native.Tests/Resources/beatmaps/catch/Icon For Hire - Make a Move (Speed Up Ver.) (Sotarks) [Ascendance's Overdose].osu" -m MF -m FL

// Performance
dotnet run -- simulate catch "../../osu-native/osu.Native.Tests/Resources/beatmaps/osu/Kenji Ninuma - DISCOPRINCE (peppy) [Normal].osu"
dotnet run -- simulate catch "../../osu-native/osu.Native.Tests/Resources/beatmaps/catch/Lite Show Magic (t+pazolite vs C-Show) - Crack Traxxxx (Fatfan Kolek) [Spec's Hi-Speed Overdose].osu" -m DT -m FL --combo 519 --misses 17 --tiny-droplets 15 --droplets 35
dotnet run -- simulate catch "../../osu-native/osu.Native.Tests/Resources/beatmaps/catch/Hanatan - Airman ga Taosenai (SOUND HOLIC Ver.) (Natsu) [Zero's Overdose].osu" -m FF -m EZ --misses 2 --combo 860 --tiny-droplets 212
dotnet run -- simulate catch "../../osu-native/osu.Native.Tests/Resources/beatmaps/catch/Icon For Hire - Make a Move (Speed Up Ver.) (Sotarks) [Ascendance's Overdose].osu" -m MF --combo 204 --misses 3 --tiny-droplets 11
```
**mania**
```
// Difficulty
dotnet run -- simulate mania "../../osu-native/osu.Native.Tests/Resources/beatmaps/osu/Kenji Ninuma - DISCOPRINCE (peppy) [Normal].osu"
dotnet run -- simulate mania "../../osu-native/osu.Native.Tests/Resources/beatmaps/mania/xi - FREEDOM DiVE (razlteh) [Blocko's 7K Black Another].osu"
dotnet run -- simulate mania "../../osu-native/osu.Native.Tests/Resources/beatmaps/mania/MYTH & ROID - STYX HELIX (Tsukuyomi) [victorica's Hard].osu" -m DT -m FI
dotnet run -- simulate mania "../../osu-native/osu.Native.Tests/Resources/beatmaps/mania/Soleily - Renatus (ExPew) [Another].osu" -m IN

// Performance
dotnet run -- simulate mania "../../osu-native/osu.Native.Tests/Resources/beatmaps/osu/Kenji Ninuma - DISCOPRINCE (peppy) [Normal].osu"
dotnet run -- simulate mania "../../osu-native/osu.Native.Tests/Resources/beatmaps/mania/xi - FREEDOM DiVE (razlteh) [Blocko's 7K Black Another].osu" --misses 4 --mehs 3 --oks 12 --goods 7 --greats 31
dotnet run -- simulate mania "../../osu-native/osu.Native.Tests/Resources/beatmaps/mania/MYTH & ROID - STYX HELIX (Tsukuyomi) [victorica's Hard].osu" -m HD -m DT --misses 34 --mehs 8 --oks 96 --goods 40 --greats 117
```