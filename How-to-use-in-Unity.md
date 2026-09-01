# Pre-requirement
1. If not already done, create an `Animator Controller` and apply it on your Avatar Animator
2. Add the script `Avatar Animator Data Container` on the same GameObject that the Animator
<p align="center"><img width="436" height="362" alt="Script" src="https://github.com/user-attachments/assets/f5a40465-f4b5-4fa3-88d6-708e36cf45f0" /></p>

# In the Animator Controller
1. Create or rename the layer to start with `AvatarAnimator` 

    1. If you create it don't forget to set it's weight to 1

    2. You can create multiple Layer as long as they start by `AvatarAnimator`

2. Add your Animation clips and the transition between them (Read `How to make transitions` below)

3. In the Parameters tabs, you can add different types of parameter that are handle by the mod.

 - As Tigger: `Input=...`  
Put this to animate using your inputs.

`Input=<Type>:<Key1>(+<Key2>);<Type>:<Key>`  
\<Type\>:  `Keyboard`, `Controller`  
\<Key\>:  
`Keyboard.<KeyCodeName>` [KeyCodeNames](https://docs.unity3d.com/6000.5/Documentation/ScriptReference/KeyCode.html)  
`Controller.<ControllerInputs>` ( `A` `B` `X` `Y` `LeftGrip` `RightGrip` `LeftTrigger` `RightTrigger` `Menu` `SecondaryMenu` `LeftThumbStick` `RightThumbStick` `LeftTouchPad` `RightTouchPad`)  
Exemple: Input=Keyboard.T;Controller.LeftThumbStick

 - As Int: `Random(max)`  
Put this to select a random transition among multiple.  
Change `max` to the number of transition from a state.  
And for each transition set it to `Equals` and a coresponding number between 0 and Max.  

 - As Float: `Health`  
Put this to Animate using the health of your avatar.  

 - As Float: `Timer`  
Put this to play an animation after some time.  
And for each transition set it to `Greater` and the number of sec  

 - As Int: `Cyclic(Count)`  
Put this to select a transition cyclicly among multiple.  
Change `Count` the number of transition from a state.  
And for each transition set it to `Equals` and a coresponding number between 0 and Count.  

 - As Tigger: `WaitEndClip`  
Put this to wait for the clip to stop playing completly once before allowing the state change.  

Once done, add in the transition the condition to change to the next state.  
<p align="center"><img width="1268" height="692" alt="Animator" src="https://github.com/user-attachments/assets/d4153614-b18a-45db-ac5b-5d989e71baf7" /></p>

If a transition doesn't have a condition don't forget to chech `Has Exit Time` otherwise uncheck it.

To Trigger a transition to another Animation, you have to validate all Conditions. If you want to have multiple Conditions but only a part are required to trigger the transition, simply add more transition between the same Animations.

It is possible to have an Animation without transitions IN/OUT. In that case, this animation can only be played using the BoneLib Menu Page `AvatarAnimator`

## How to make transitions
### Cyclic
<p align="center"><img width="627" height="238" alt="Cyclic" src="https://github.com/user-attachments/assets/61692d81-db4d-47bb-b304-0c536fce7ed3" /></p>

This is the most simple way to set transitions between multiple Animation. Doing this can allow you to use only one trigger Input to iterate through every animation. But you have to play every animation that are between the animation that you want and the one currently playing.  

### Forth and back
<p align="center"><img width="590" height="292" alt="F&B" src="https://github.com/user-attachments/assets/b580cbcd-23c6-4bb1-b760-8095e49de164" /></p>

For this one you can ether use multiple Inputs for each Out transitions or use `Random` or `Cyclic` to select one using only one Input.

# After in the script
<p align="center"><img width="436" height="362" alt="Back to the script" src="https://github.com/user-attachments/assets/c2663cd7-99b5-4e54-aa9b-74d41eb01212" /></p>

All the logs of the buttons are writen in the mini console below the buttons.
1. Once you are done with the Animator Controller, push the `Populate Data` button.  
This with trigger the collect data in the Controller and check if there is any mistake.  
Each red messages indicate an error that must be corrected
2. You can use the `Test Data` button to look at the collected data
3. Once your are done, use `Compact Data` to store the data of your Controller as a string in `Compacted Data` field.
4. You can now pack the pallet like normal and in the game 

# Add Audio
Audio clip can also be played using Animation clip. To do that, 
1. Import your audio clip(s).
2. Add on your Avatar an `Audio Sources`, add your audio clip, check `Play on Awake` and Disable the component.
<p align="center"><img width="418" height="393" alt="image" src="https://github.com/user-attachments/assets/c2b58c48-93ba-4d87-90c2-0354eaf919c0" /></p>

3. Go into your Animation clip and add the property `Audio Sources.Enabled`
4. at 0.00 Disable, 0.01 Enable, \<Clip Duration\> Disable
<p align="center"><img width="694" height="328" alt="image" src="https://github.com/user-attachments/assets/282e7b0c-9d90-46fe-a5c2-f32edeb2bf3c" /></p>

Note: If you want the audio to only be played once, you can ether uncheck `Loop Time` of the Animation clip or 
1. Create another Animation clip with just the audio 
2. Duplicate the Entier Graph on another Layer in the Animator
3. Remove for each states the Motion
4. Add for the wanted State your clip

