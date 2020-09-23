Star Rating is what determines the difficulty of a map, the higher the SR the harder the map is. 

# Rating Formula

Star rating is determined by first looking at how difficult certain skills required in the map are
These skills, speed and aim, are combined using the formula below to determine the overal star rating
r_a and r_s are the speed aim rating and the speed rating respectively (each multiplied by a constant)

 [[/Images/StarRatingFormula.png]]

## Aim 

Aim in Tau is determined largely by 2 factors:
1. The distance between 2 notes 
2. The Angle required to reach each note

[[/Images/AngleDistance.png]]

### Jump Angle
The jump angle as shown in the graph above is found using the inscribed angle theorem. The Blue angle is easily measured by subtracting angles. The Red angle, as said by the theorem is half the blue angle

![](https://encrypted-tbn0.gstatic.com/images?q=tbn%3AANd9GcTUFv8ZTiNAecitOoJZQAIoeYYiNMd82pjorw&usqp=CAU)

### Angle Bonus 

The bonus that we give certain angles depends on how hard that type of pattern is to hit. Since hexagon shaped patterns are some of the hardest to hit, the peak of the graph is at 5pi/6 radians. The bonus is the max between a value based on jump distance, and a value based on the angle. This ensures a bonus for hard angles while mainting that "easier" angles aren't worthless

[[/Images/AngleBonus]]

The formula used to find the above graph 

[[/Images/AngleFormula.png]]

### Padle Size
Other factors such as the paddle_size and note type also influence aim difficulty. The bonus below for paddle_size (0-10) is multiplied by each aim strain

[[/Images/PaddleGraph.png]]


