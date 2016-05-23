# **2016 Version**

This is a page dedicated to things that are specific to the 2016 version of the app for the FIRST Stronghold game.  

### Match Scouting
#### Autonomous

|Label|ID|Type|Description|
|-----|--|----|-----------|
|Starting Position|auto_start_position|CustomSpinner|What defense the robot is starting in front of or if they are in front of the secret passage or in the spybot position.|
|Defenses|auto_reach_cross|CustomRadioButtons|Whether the robot got a reach or cross of the defense it started in front of. The Starting Position needs to be set to what was reached or cross if the robot reaches/crosses a different defense than what it was in front of and this needs to be noted.|
|High Goal|auto_high_shot|CustomShot|Keeps track of the number of high goal shots made or missed during autonomous.|
|Low Goal|auto_low_shot|CustomShot|Keeps track of the number of low goal shots made or missed during autonomous.|

#### Teleoperation

|Label|ID|Type|Description|
|-----|--|----|-----------|
|Defense 1 (Low Bar)|teleop_defense_1|CustomDefense|Marks the number of crosses of the low bar and how long it took to cross it.|
|Defense 2|teleop_defense_2|CustomDefense|Marks the number of crosses of the defense in position 2 and how long it took to cross it.|
|Defense 3|teleop_defense_3|CustomDefense|Marks the number of crosses of the defense in position 3 and how long it took to cross it.|
|Defense 4|teleop_defense_4|CustomDefense|Marks the number of crosses of the defense in position 4 and how long it took to cross it.|
|Defense 5|teleop_defense_5|CustomDefense|Marks the number of crosses of the defense in position 5 and how long it took to cross it.|
|High Goal|teleop_high_shot|CustomShot||
|Low Goal|teleop_low_shot|CustomShot||

#### End Game

|Label|ID|Type|Description|
|-----|--|----|-----------|
|Tower|endgame_challenge_scale|CustomRadioButtons||

#### Fouls

|Label|ID|Type|Description|
|-----|--|----|-----------|
|Foul|foul_standard|CustomCounter||
|Tech Foul|foul_tech|CustomCounter||
|Yellow Card|foul_yellow_card|CustomCheckbox||
|Red Card|foul_red_card|CustomCheckbox||

#### Post Match

|Label|ID|Type|Description|
|-----|--|----|-----------|
|DQed|post_dq|CustomCheckbox||
|Stopped Moving|post_stopped|CustomCheckbox||
|Didn't Show Up|post_didnt_show_up|CustomCheckbox||
|Notes|post_notes|CustomEdittext||

### Pit Scouting
#### Robot Picture
#### Dimensions

|Label|ID|Type|Description|
|-----|--|----|-----------|
|Robot Width (in)|pit_robot_width|CustomNumeric||
|Robot Length (in)|pit_robot_length|CustomNumeric||
|Robot Height (in)|pit_robot_height|CustomNumeric||
|Robot Weight (lbs)|pit_robot_weight|CustomNumeric||

#### Misc

|Label|ID|Type|Description|
|-----|--|----|-----------|
|Drivetrain|pit_drivetrain|CustomEdittext||
|Number of CIMs|pit_number_cims|CustomCounter||
|Programming Language|pit_programming_language|CustomSpinner||

#### Notes

|Label|ID|Type|Description|
|-----|--|----|-----------|
|Pit Notes|pit_notes|CustomEdittext||

### Team View
#### Visuals
#### Pit Data
#### Match Data
#### Notes
#### Schedule

### Match View

### Event View

### Pick Lists
