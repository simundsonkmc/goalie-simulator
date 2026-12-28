# Goalie positioning simulator

A free ice hockey goaltending simulator that runs in any phone or computer browser. Drag yourself and the puck around the rink and see the net the way the puck sees it.

**Open it: https://simundsonkmc.github.io/goalie-simulator/**

![The position lab: an overhead rink on the left, and the net as the puck sees it on the right, with open net in red](images/position-lab.png)

## What you can do

- **Position lab:** place the puck and yourself anywhere, get live coaching on angle and depth, and take shots. Stances are set, butterfly, RVH and VH.
- **Shooter:** choose a left or right shot and a close, normal or far release. The shooter's body stays put and the puck moves, so you can see how much the angle changes. The player waiting for a pass has the same choices, set separately.
- **Passes:** turn on "Pass option" and press "Send the pass" to move the puck across while you stay put, so you can see what the pass opens up. Press it again to send it back.
- **Depth with a second attacker:** the best spot moves deeper when a pass would mean a long push with little time, and stays further out when it wouldn't. Playing a bit deeper than that costs no points. After a live play with a pass, you see how deep you were when it left and how far you had to push.
- **Your hands:** press "Place my hands", then drag your glove, blocker and elbows in the picture or use the sliders. Coverage updates as you go, and your hand position carries into drills and live shots.
- **Drills:** ten scored drills, including breakaway, 2-on-1, cross-ice one-timer, behind the net and RVH or VH.
- **Live shots:** plays develop in real time. Get to the shot line early and be still at the release. Drop into the butterfly with B, Space, the on-screen button or a second finger on the ice, or let the goalie drop on low shots. Shooters can pull the puck in or push it out just before they shoot.

In the puck's view, red is open net and yellow is net you can reach in time.

## Screenshots

**Shooter and hands:** a right shot with a far release, and the glove, blocker and elbows ready to drag.

![The position lab with the hand controls open and yellow dots on the glove, blocker and elbows](images/shooter-and-hands.png)

**Drills:** place yourself, then check your spot against the best one.

![A 2-on-1 drill after checking, with the best spot circled and the open net shown in red](images/drill-result.png)

**Live shots:** each play ends with a breakdown of where you were when the puck arrived.

![A save in live shots, with the goalie partway into the butterfly](images/live-shots.png)

**On a phone:** drag to move, and hit the big button to drop.

<img src="images/phone-live.png" width="320" alt="Live shots on a phone, with the goalie's view, the rink and a large Butterfly button">

**Four habits:** the mistake and the fix, side by side, from the puck's view.

![Pairs of pictures comparing good and bad angle, squareness, depth and being set](images/four-habits.png)

## RVH or VH: where the numbers come from

![RVH and VH side by side in three situations, with NHL save percentages](images/rvh-vs-vh.png)

No public stats record which post technique a goalie used, so nobody can quote a true save percentage for each one. The page shows NHL save percentages by situation instead. They were counted from about 968,000 shots on goal (2010–11 to 2022–23) in [hockeyR-data](https://github.com/danmorse314/hockeyR-data).

| Situation | Save % | Shots |
|---|---|---|
| Dead angle, more than 20 ft out | 97.1 | 26,715 |
| Dead angle, inside 20 ft | 92.3 | 16,576 |
| Wraparound | 93.9 | 11,002 |

- "Dead angle" means 70 to 90 degrees off the middle of the ice, not counting wraparounds and rebounds. Distance is to the middle of the net.
- Empty nets and shootouts are left out. 2023–24 is left out because its data comes from a different feed.
- Shot locations are recorded by hand, so they can be off by a few feet.
- Which stance to use in each spot is coaching guidance, not something these numbers prove.

## Sources and credits

**NHL shot data:** [hockeyR-data](https://github.com/danmorse314/hockeyR-data) by danmorse314, scraped from NHL play-by-play with [hockeyR](https://github.com/danmorse314/hockeyR). The save percentages above were calculated from it for this project.

**RVH and VH guidance:**

- [RVH vs Overlap, what's better?](https://members.thecoachessite.com/article/rvh-vs-overlap-whats-better) (The Coaches Site): overlap for a short-side threat with no backdoor option, RVH for dead angles with pass options
- [Performing the Reverse Vertical Horizontal](https://www.goaliemonkey.com/learn/performing-the-reverse-vertical-horizontal) (GoalieMonkey): RVH for wraparounds, sharp angles and plays at the near post
- [Goaltending Program Book](https://cdn1.sportngin.com/attachments/document/cbea-3028700/Goaltending_Program_Book.pdf) (PDF): how RVH and VH are defined
- [RVH goalie technique under microscope during Playoffs](https://www.nhl.com/news/rvh-goalie-technique-under-microscope-318463586) (NHL.com): the gap over the short-side shoulder
- [Penguins and Islanders goalie breakdown](https://www.pensburgh.com/2021/5/13/22433968/tristan-jarry-vs-semyon-varlamov-penguins-islanders-series-preview) (PensBurgh): RVH replacing VH around 2012

**Depth with a pass threat:**

- [How To Play The Toughest Position In Sports](https://deadspin.com/how-to-play-the-toughest-position-in-sports-1742342331/) (Deadspin): playing further back shortens the push on every lateral play, and goalies who play high are taught to move back while the puck is passed side to side
- [Analytics with Alison: The Art of the Pass](https://www.nhl.com/kraken/news/seattle-kraken-analytics-with-alison-art-of-passing-330693758) (NHL.com): passes across the slot force a goalie to move and open up more net

Neither article gives distances. How much deeper to play, and the pass and push speeds behind it, are estimates made for this project.

The RVH and VH articles were used through search excerpts, not read in full, so check the originals for detail. The advice in the simulator is a simplified blend of them and general coaching practice, and none of these authors have reviewed or endorsed it.

## Good to know

- Your settings and scores stay in your own browser.
- The rink and net use NHL dimensions. Reach and reaction time are simplified estimates, so use the scores to compare positions, not to predict a save percentage.
- How far the puck sits from the shooter's body in each release, and the goalie's arm lengths, are also estimates made for this project. They don't come from a published source.
- Hand position applies in the set stance and butterfly. RVH and VH use fixed hands.
- Coaches differ on depth and post play. If yours teaches it another way, go with your coach.

## Running it yourself

Everything is in `index.html`. Download it and open it in a browser. There is nothing to install or build.
