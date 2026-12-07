---
# Sequence ID (lowest number (0) appears first on the page)
sequence_id: 9

# Season (pages for the appropriate season will automagically pool all speakers that gave a talk in the season)
season: fall2026

# Name of the speaker
name: "Andreea Bobu"

# Link to the speaker's webpage
webpage: https://www.mit.edu/~abobu/

# Primary affiliation of the speaker
affil: "MIT"
# Position at the primary affiliation
position: "Assistant Professor"
# Link to the speaker's primary affiliation
affil_link: https://clear.csail.mit.edu/index.html

# Secondary affiliation of the speaker
affil2: 
# Position at the secondary affiliation
position2: 
# Link to the speaker's secondary affiliation
affil2_link: 

# An image of the speaker (square aspect ratio works the best) (place in the `assets/img/speakers` directory)
img: andreea_bobu.jpg

# Talk title
title: "Towards Human-Aligned Robot Learning"

# Date of the talk
talkdate: 10 December 2026

# Time of the talk
talktime: 11:00 hrs ET

# Link to the talk
talklink: https://www.youtube.com/embed/mcpBgUjZcsY

# Talk abstract
abstract: |-
  Robots are becoming more capable: a single pretrained policy can now sort laundry or open a drawer in many valid ways. But while scale might eventually close the capability gap, it can’t close the alignment gap. Where a person keeps their medicine or which surfaces they consider off-limits is knowledge that is personal, specialized, or situational, so it has to come from the person. Unfortunately, human feedback is not as well behaved as what most of our learning algorithms assume. It is sparse: people only have the time or patience to give a handful of demonstrations or corrections. It is varied: different people phrase the same instruction in many ways and often omit things they want because they expect to be understood. Someone who asks the robot to “put away the wine glass” would probably not add that it should avoid the overfilled cupboard. And it is suboptimal: nonexperts can't attend to every aspect of a task at once, so their teaching will be inconsistent. The key insight in this talk is that pretrained models already have the common sense for base capability; what they’re missing is what the particular person wants. Treating them as correctable priors lets the robot save the person’s feedback for what only they can give. I will discuss three ways to do this: 1. when feedback is sparse, combine modalities that are incomplete in complementary ways, where language tells the robot what matters and demonstrations or physical corrections tell it how; 2. when feedback is varied, separate what the task is, which a pretrained policy already knows how to do, from what the person wants, which can be captured in a value map and used to adapt how the robot behaves in the world; and 3. when feedback is suboptimal, the robot should detect which aspects of the task were demonstrated imperfectly and ask targeted questions about those. Together, these directions show that as robots become more capable, the hard part shifts from teaching them skills to learning what each person wants from them.
---

<!-- Whatever you write below will be disregarded -->
