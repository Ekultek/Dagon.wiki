# Verifying a hash type in Dagon
Verifying a hash type is pretty simple in Dagon, the hash will be run through some regular expressions and if a match is found it will output what was most likely used during the hashing phase:
![hash_verf](https://user-images.githubusercontent.com/14183473/27554601-8a5a1ddc-5a74-11e7-8bfd-84846148571f.PNG)

Dagon also provides an option for you to view all (as far as implemented) possible hashing algorithms used:
![hash_verf_all](https://user-images.githubusercontent.com/14183473/27554639-b06029fe-5a74-11e7-85de-102148cd55f6.PNG)

# Verifying a file full of hashes
Dagon also has the capability to verify a file full of hashes:
Verify the most likely algorithm:
![hash_list](https://user-images.githubusercontent.com/14183473/27555936-443fdd14-5a79-11e7-888c-6b9c26fd0c01.PNG)
Most and least likely algorithms: 
![hash_list_least_like](https://user-images.githubusercontent.com/14183473/27555966-5b8a4090-5a79-11e7-9630-07f02cd35b72.PNG)
Verify the algorithm without being questioned:
![hash_list_batch](https://user-images.githubusercontent.com/14183473/27556141-05dedb96-5a7a-11e7-9c5d-afb501e3846e.PNG)

# Cracking a hash without a wordlist
Dagon has the functionality to create it's own wordlists to use for cracking, if a wordlist is not passed as an argument, it will run a regular expression to verify that a wordlist has not been created already and attempt to create one. If for any reason Dagon runs out of mutations while creating the wordlist it will prompt you to either continue, or just use what was created. If you continue it will add +2 to the wordlist length and try again:
![wordlist_creation](https://user-images.githubusercontent.com/14183473/27554998-ea675b80-5a75-11e7-9875-7f3fe65f24c8.PNG)

# Cracking a hash with a wordlist
If you would like to use your own wordlist, you can pass a wordlist to read from, Dagon will read from that wordlist in an attempt to crack the hashes:

![wordlist_read](https://user-images.githubusercontent.com/14183473/27555089-433dc74e-5a76-11e7-9871-79929977f6be.PNG)

# Cracking a file full of hashes
Dagon is capable of cracking a file full of hashes with automatic verification:
![crack_hash_list](https://user-images.githubusercontent.com/14183473/27556039-a156fa14-5a79-11e7-8026-92357ced8d8b.PNG)

You can also crack a file full of hashes without being questioned:
![crack_hash_list_batch](https://user-images.githubusercontent.com/14183473/27556172-301608f8-5a7a-11e7-83b5-bd1185289c65.PNG)

# Downloading a wordlist
Dagon has the capability of downloading a wordlist for you, all you have to do is pass a flag and watch it download, it will even tell you how long it took to download the wordlist:

![download](https://user-images.githubusercontent.com/14183473/27555724-6a0503cc-5a78-11e7-81e1-0d4a40f94f19.PNG)
![download_done](https://user-images.githubusercontent.com/14183473/27555734-79487db4-5a78-11e7-8488-c04ba4c507eb.PNG)


# Salting the passwords
There are many options to salt the passwords using Dagon.
![salt_manip](https://user-images.githubusercontent.com/14183473/27555168-8c5f7a44-5a76-11e7-8886-497a9196adae.PNG)

Random salts, you have the options to create random salts and add a random placement to the hash:
![rand_salt](https://user-images.githubusercontent.com/14183473/27555208-a99c53d4-5a76-11e7-9d42-4986bcbc66f4.PNG)

Your own custom salt and placement, if you already know the salt that was created you can create your own and give it a placement, back or front:

![custom_salt](https://user-images.githubusercontent.com/14183473/27555254-cb20fbc2-5a76-11e7-809a-5891706f3efd.PNG)

Urandom salts, random uncode salting is used fairly often, so you can always create that as well:
![urandom_salt](https://user-images.githubusercontent.com/14183473/27555291-ebc0bb2e-5a76-11e7-91e3-a33b7de00d1f.PNG)

Use just random characters as the salting, you can always give the option to use just random characters as the salt:
![char_salt](https://user-images.githubusercontent.com/14183473/27555575-ce2f01dc-5a77-11e7-9253-97df805177ca.PNG)

And of course you can also use a mixture of numbers and characters:
![int-char_salt](https://user-images.githubusercontent.com/14183473/27555600-ec83dac2-5a77-11e7-9359-59e87bf37e2f.PNG)


# Timing the speed
Dagon allows you to see how fast it is trying to crack your hash by allowing you to run a benchmark test. It will start a clock and the second it stops it will stop the clock, then output the time it took for the process to finish:
![benchmark](https://user-images.githubusercontent.com/14183473/27556251-6fe0f376-5a7a-11e7-9595-e3b4b7132d60.PNG)

# Showing the available algorithms
Dagon provides a way to show you the available algorithms that have been implemented so far, it will also show you the identification number to use when specifying an algorithm:
![avail_algs](https://user-images.githubusercontent.com/14183473/27556505-765f0eb2-5a7b-11e7-8b7b-de956203e44c.PNG)

You can also display the algorithms in the process of being created:
![avail_algs_all](https://user-images.githubusercontent.com/14183473/27556535-9b4bab4a-5a7b-11e7-97d3-1d397344f7cf.PNG)

That's about all that Dagon is capable of as of now, for a full extensive break down on the flags and what they are capable of doing, please see the flags page [here](https://github.com/Ekultek/Dagon/wiki/Flags-overview)