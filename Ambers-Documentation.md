I was responsible for the implementaion of the crews UI and a shop UI. 

> [GUI Demo Video](https://github.com/SteveParker-github/SirenGame/blob/63096d187cfc70efaf75a911dc3eaa10facb8857/Documents/SirenDemo.mp4)


***

# Files/Folders changed:

### Content/:

    SirenGameMode (GameMode BP)
> [SirenGameMode Screenshots](https://github.com/SteveParker-github/SirenGame/tree/crew-health/Documents/SirenGameMode)

## SirenGameMode Functions: 
* _**SetHealth**_ and _**SetStamina**_ are functions that returns a random float between 10 and the input value Max
* _**SetRegen**_ returns a random float between 0.1 and 2.0 that will represent the characters stamina regeneration rate
* _**CreateNameArray**_ that gathers data from the data table Names and puts the column _FirstName_ into an array _FirstNames_ and the column _LastName_ into an array _LastNames_ 
* _**GetRandomName**_ selects a random first and last name from the variables _FirstNames_ and _LastNames_ and returns the selected names.
* _**CreateName**_ calls on the function _**GetRandomName**_ and casts them to a _CharacterName Structure_ and returns the result.
* _**RoundFloat**_ takes in a float, multiplies it by 100, calls the built-in method Round, then divides the result by 100 and returns the resulting float.
* _**SetValue**_ takes in the variables _CharacterType_, and the values of a characters _health_,_stamina_, and _regen_. Value is initially based off a specified number for each _class type_. Then it calls on the function _**RoundFloat**_ to manage (_Value_ * _Regen_) +((_Value_ * _Health_) +(_Value_ * _Stamina_)) and the result is assigned to _Value_ which is then returned. 
* _**CreateCaptain**_, _**CreateRower**_, _**CreateArcher**_, and _**CreateSoldier**_ take in a _Name_ and calls _**SetHealth**_,_**SetStamina**_,_**SetRegen**_, and _**SetValue**_ and then makes a _character_ by inputting all the functions returning values into a _Character Structure_ and then returns that _character_. The difference between the classes corresponding functions are the max values inputted into _**SetHealth**_ and _**SetStamina**_, with each class having different numbers that reflect their classes strengths and weaknesses.
* _**CreateCharacter**_ takes in a _CharacterType_.  It calls the _**CreateName**_ function, and calls either _**CreateCaptain**_, _**CreateRower**_, _**CreateArcher**_, or _**CreateSoldier**_ depending on the corresponding _CharacterType_. It inputs the Name value given from _**CreateName**_ into the corresponding function. Then it returns the _Character_ returned from that function. 
* _**FillCrewArrays**_ takes in the structure _CrewCount_ which specifies how many of each class should be added to the _crew_ and whether or not the crew created is for the player or not. (Giving the potential to later implement crew creation for enemy crews. This function calls the _**CreateCharacter**_ Function and then returns a _Character Captain_ and _Character Arrays_ for _Rowers_, _Arches_, and _Soldiers_. 
* _**SetTotalStaminaHealth**_ takes in a _Character_, and floats representing _health_ and _stamina_. This function adds the characters health value to the inputted health value and the same for stamina. It then returns the total for the health and stamina values. 
* _**GetTotalHealthStamina**_ takes in a _Character Array_ and floats for Health and Stamina. It loops through the array and inputs the character at that index, and the values health and stamina into the function _**SetTotalStaminaHealth**_. Once the loop is done it returns the values for health and stamina.
* _**CallTotalHealthStamina**_ takes the inputs _Character Captain_, and _Character arrays_ for _Archers_, _Soldiers_, and _Rowers_. For the arrays, it calls _**GetTotalHealthStamina**_, and for the captain it calls _**SetTotalStamina**_.  Then it returns the totals for Health and Stamina. 
* _**CreateCrew**_ takes in the _CreateCrew Structure_ and calls _**FillCrewArrays**_ with the input. It then calls _**CallTotalHealthStamina**_ and inputs the values returned from _**FillCrewArrays**_. Then it creates a _Crew Structure_ based off the returned values of _**FillCrewArrays**_ and **_CallTotalHealthStamina_** and returns the _Crew Structure_. 
* _**SetHireable**_ calls the _**CreateCharacter**_ function in a loop and inserts the returning _Characters_ into a character array and returns the array 
* _**GetCharacterInfoStr**_ takes in a _character_ and create a text displaying the data based off the characters information and returns the text
* _**SetHireableStrArray**_ take in a character array__ and loops through the characters and calls _**GetCharacterInfoStr**_ and then sorts them into text arrays based off the _characters class type_.
* _**CreateHireable**_ calls _**SetHireable**_ and _**SetHireableStrArray**_
* _**GameSetup**_ calls _**CreateNameArray**_, _**CreateHireable**_, and _**CreateCrew**_ and inputs _**CreateCrews**_ output into a _Ship Structure_ with base values for the _player_. 
* The _**Construction Script**_ calls _**GameSetup**_

***

### Content/Characters:

    Character (structure)
    CharacterName (structure)
    CharacterType (ENUM)
    Names (Data Table)


### Content/Characters/Ship:

    CreateCrew (structure)
    Crew (structure)
    Ship (structure)
    ShipBase (structure)

> [Structures Screenshots](https://github.com/SteveParker-github/SirenGame/tree/crew-health/Documents/Structure)

***

### Content/GUI/Blueprints:

    CrewUI (Widget BP)
    HireableUI (Widget BP)
    MemberInfo (Widget BP)

> [CrewUI Screenshots](https://github.com/SteveParker-github/SirenGame/tree/crew-health/Documents/CrewUI)

> [HireableUI Screenshots](https://github.com/SteveParker-github/SirenGame/tree/crew-health/Documents/HireableUI)

> [MemberInfoTemplate Screenshots](https://github.com/SteveParker-github/SirenGame/tree/crew-health/Documents/MemberInfoTemplate)

## MemberInfo Functions:

* _**SetClassImg**_ takes in a _Character_ and returns an image based off the _characters class type_
* _**SetClassbrush**_ take in an image and returns a _brush_ made from that image
* _**SetClass**_ takes in a _character_ and calls _**SetClassImg**_ and _**SetClassBrush**_ 
* _**EditMember**_ calls _**SetClass**_
* _**Edit**_ takes in a _character_ and calls _**EditMember**_ and returns a reference to _self_
* _**Create**_ takes in a _character_ and calls _**Edit**_ and returns _**Edits**_ _output_
* _**GetMemberNameText**_,_**GetMemberStaminaRateText**_,_**GetStaminaText**_, and _**GetHealthText**_ are _pure functions_ that return a text version of variables from the variable _Member_
* _**GetMemberStaminaPercent**_ and _**GetMemberHealthPercent**_ are _pure functions_ that calculate the _percentage_ of _health_ or _stamina_ left and return the value


## CrewUI Functions:

* _**GetShipHealthText**_, _**GetCrewHealthText**_, and _**GetCrewStamina**_ are _pure functions_ that returns either _ships health_, _crews total health_, or _crews total stamina_ as a text
* Get _**CrewStaminaBarPercent**_ and _**GetCrewHealthBarPercent**_ are _pure functions_ that workout the percentage of either _health_ or _stamina_ left and returns that value.
* _**ClearCrew**_ removes all data stored in _Characater Arrays Archers_, _Rowers_, _Soldiers_, and _CrewArray_
* _**SetCrewArray**_ Loops through the _Character Arrays_ _Archers_,_Soldiers_, and _Rowers_ and adds the _characters_ to _Crew Array_
* _**SetCrew**_ Calls _**ClearCrew**_ and _**SetCrewArray**_ and fills variables with data from _SirenGameMode’s Player_ variable
* _**GetGridPos**_ takes an _index_ and works out what _row_ and _column position_ that index would be located and returns those variables
* _**AddMemberPanel**_ calls _**GetGridPos**_ and adds a _MemberInfo Widget_ into a _uniform grid_ at the location given by _**GetGridPos**_ and returns the _MemberInfo Widget_ information
* _**EditMemberPanel**_ calls _MemberInfo’s_ _**EditMember**_ function
* _**EventConstruct**_ calls _**SetCrew**_ and _**EditMemberPanel**_

***

### Content/Maps:

    Siren_leg1 (level)

> [Level Screenshots](https://github.com/SteveParker-github/SirenGame/tree/crew-health/Documents/LevelBP)
## Level Blueprint Functions:

* _**SetUIGM**_ sets _SirenGameMode_ for _CrewUI_ and _HireableUI_
* _**SetHireable**_ gets _Hireable_ from _SirenGameMode_ and assigns that to a variable _Hirable_
* _**SetGM**_ casts the Game Mode to _SirenGameMode_
* _**StartGame**_ calls _**SetGM**_, _**SetHirable**_, _**SetUIGM**_ and creates _CrewUI Widget_ and _Hireable Widget_

The _**Event Graph**_ has:

* _**BeginPlay**_, which calls _**StartGame**_. 
* _**OnTabPressed**_ which displays _CrewUI_
* _**OnBackspacePressed**_ which displays _HireableUI_

***

### Content/StringTableCSV:

    Names (CSV)


### Content/GUI/assets:

   ![Img of assets used](https://github.com/SteveParker-github/SirenGame/blob/7f286858dac884ae5b41f85e163a0fbf17ee3fe2/Documents/assets.png)

