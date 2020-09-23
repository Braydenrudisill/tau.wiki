Star Rating is what determines the difficulty of a map, the higher the SR the harder the map is

# Rating Formula

Star rating is determined by first looking at how difficult certain skills required in the map are.
These skills, speed and aim, are combined using the formula below to determine the overal star rating.

R_a and R_s are the speed aim rating and the speed rating respectively (each multiplied by a constant)

 [[/Images/StarRatingFormula.png]]

## Aim 

Aim in Tau is determined largely by 2 factors:
1. The distance between 2 notes (jump distance)
2. The Angle required to reach each note (jump angle)

[[/Images/AngleDistance.png]]

### Jump Angle
The jump angle as shown in the graph above is found using the inscribed angle theorem. The Blue angle is easily measured by subtracting angles. The Red angle, as said by the theorem is half the blue angle

![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcTUFv8ZTiNAecitOoJZQAIoeYYiNMd82pjorw&usqp=CAU)

### Angle Bonus 

The bonus that we give certain angles depends on how hard that type of pattern is to hit. Since hexagon shaped patterns are some of the hardest to hit, the peak of the graph is at 5pi/6 radians. The bonus is the max between a value based on jump distance f(x), and a value based on the angle g(x). This ensures a bonus for hard angles while mainting that "easier" angles aren't worthless

[[/Images/AngleBonus.png]]

The formula used to find the above graph ( S_time is strain time, time between notes in jump ). TravelDistance is the normalized distance between the start and end position of the previous hit object. For notes this would be 0, but for tau sliders, the size of the slider would affect aim. Thresh is the floor for how low S_time can get, this is to prevent very low numbers (aka streams), from having an absurdely high aim strain despite not requiring much aim. Scale is kind of misnamed here, it refers to the minimum jump size before adding a bonus. Right now it's very low, but can be tuned

[[/Images/AngleFormula.png]]

### Padle Size
Other factors such as the paddle_size and note type also influence aim difficulty. The bonus below for paddle_size (0-10) is multiplied by each aim strain. Hard beats are given no aim bonus because you don't have to aim them

[[/Images/PaddleGraph.png]]

## Speed
The speed skill in Tau is determined largely the same way as speed in osu. However when it comes to hard beats, they affect speed since it's difficult to quickly switch between beats / hard beats. For now, hard beats multiply the speed strain for that strain peak by 1.5, but a more in depth system will be made for the final version

The speed skill has its own angleBonus which means that spaced streams (which since tau is played on a circle would have more acute angles) would be weighted harder

[[/Images/SpeedGraph.png]]

The speed bonus itself is calculated by the below formula where x is the time between each note, s_bal is a speed balancing constant (40) to tune, and minspeed in the minimum speed required to get a speed bonus, everything else is capped at a bonus of 1

[[/Images/SpeedBonusForm.png]]