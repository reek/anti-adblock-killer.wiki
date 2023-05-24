When the AAK script is running, it prevents Gleam competitions from being entered.  Once you've filled in the details and attempt entry, the entry spins indefinitely:

<img width="569" alt="image" src="https://github.com/reek/anti-adblock-killer/assets/134539/0cfb7225-8e33-4df0-87ba-13298af787ec">

This is the error causing the issue:

<img width="811" alt="image" src="https://github.com/reek/anti-adblock-killer/assets/134539/e7778577-52d9-420c-bbd6-ea6be827dc64">

To reproduce this, you can give it a test from Gleam's active competitions: 
1. Go to https://gleam.io/contests
2. Choose a comp (any will do)
3. Enter contestant details
4. An entry will automatically be attempted.  With AAK, it throws an alert and the loader spins indefinitely.