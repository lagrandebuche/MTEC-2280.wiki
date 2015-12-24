For this project, Danny And I chose to take the game created on the Arduino and we modified it for python.  When the player make a choice, the Arduino plays a music.  There are three different Melodies.  One when the player makes the right choice, one when he/she does not, and one when the player win the game.

Setup of the Arduino with the speaker.  Only two wires were required:  One for the ground, one for data one pin 12


![Setup](https://github.com/lagrandebuche/MTEC-2280/blob/master/PythonProjectPicture.jpg) 

## Python Code

[Code](https://github.com/lagrandebuche/MTEC-2280/blob/master/PythonProject/PythonGameV2.py)



## Arduino Code

[Melodies](https://github.com/lagrandebuche/MTEC-2280/blob/master/PythonProject/PythonGameArduinoFinal/PythonGameArduinoFinal.ino)

### Pitch
[Pitches Code](https://github.com/lagrandebuche/MTEC-2280/blob/master/PythonProject/PythonGameArduinoFinal/pitches.h)

###Issue

When we decided to adapt our Arduino game to Python, we thought it would not be such of a deal. I was  wrong.  We have to change everything because the Arduino was very different.  Then when we got the program to work (thanks Professor), the issues started on the Arduino.  We made 3 melodies, but the game was stuck on the first one.  Later we realized than Arduino was looking for 25 notes and by consequence, did get stuck.  The game finally worked, but it was not without pain.

 