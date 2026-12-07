# Report: What Academic Keywords Reveal About a Research Field

## What I did

I took the keywords attached to 49 academic articles and asked which keywords tend to show up together. Every time two keywords appeared in the same article, I counted one shared appearance. That produced a network of 248 keywords joined by 2,141 links. Each link carries a number: how many articles the two keywords share. I then measured each keyword in two ways. Its *degree* is how many different keywords it is linked to. Its *strength* is the total number of shared appearances across all of its links.

## Main findings

**One keyword dominates.** "Organizational behavior" is the most connected keyword (linked to 166 others) and also the strongest (265 shared appearances in total). It is far ahead of the runner-up, "organizational effectiveness," which has 104 links and a strength of 144. In practice, "organizational behavior" works as the hub of the field. Many articles use it as a general label and then add more specific keywords beside it.

**The same core topics lead both rankings.** The top ten by degree and the top ten by strength contain the same keywords, including "management science," "personnel management," "decision making," "organizational structure," and "corporate governance." Only the order of the last few differs. These keywords form the shared vocabulary that connects the rest of the field.

**The strongest pairs involve the hub.** The most common pairing is "organizational behavior" with "organizational effectiveness" (11 articles), followed by "organizational behavior" with "organizational structure" (9) and with "personnel management" (8). Eight of the ten strongest pairs include "organizational behavior." The two exceptions are "organizational effectiveness" with "organizational structure" (6 articles) and "organizational sociology" with "teams in the workplace" (5 articles).

**Most links are one-offs.** About 91% of the links come from a single article, and only 44 pairs appear together in three or more. Most keyword combinations are therefore unique to one paper, and a small number of repeated pairings carry the real signal.

**Degree and strength move together.** The scatter plot shows a nearly straight upward trend (correlation about 0.99). Keywords with more links also have a higher total strength. Most keywords sit in the lower left, with a typical keyword linked to about 11 others. A few sit higher than the trend would suggest, such as "organizational behavior," meaning they are repeatedly paired with the same partners and not just linked to many different ones.

## What this means and its limits

The analysis suggests that this set of articles is organized around a few broad themes, such as organizational behavior, effectiveness, structure, and management, with many narrower topics attached to them. For someone mapping the field, those hub keywords are the best starting points.

Two limits apply. The data covers only 49 articles, so the rankings could change with more articles. I also did only light cleaning (lowercasing). Keywords that mean nearly the same thing but are worded differently, such as "management" and "management science," are counted as separate nodes, which may split some of the strength between them.



**AI use disclosure:** I used Claude Sonnet 5.5 (Anthropic) for this project. I used it during development of the project,and troubleshoot Git and GitHub setup. I reviewed the results and the report before submitting.