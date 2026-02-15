There are many competing ways to mark tree as being a palm, see Talk:Tag:natural=tree - OpenStreetMap Wiki

Among them leaf_type=palm seems most promising to me as it is not relying on botanical knowledge like being ale to decide whether something is in Arecaceae taxon.

It also does not put data that is known to be wrong (like say taxon:en=palm tree would be)

Also, I expect that there is at least one palm tree outside Arecaceae family - while “looks like palm tree leaves” seems more human-readable and decidable without expert knowledge.

5 Likes
milet (Milet)February 23, 2024, 9:23am2
The leaf_type of a palm tree should be broadleaved.
The Wikipage of leaf_type actually shows a palm tree as one of the example pictures for the value broadleaved.

To mark a tree as palm tree, other tags should be used.

6 Likes
Kovoschiz (Kovoschiz)February 23, 2024, 11:49am3
Why is taxon:en=Palm wrong? You are thinking about species:en= ? taxon= can be any level. That’s its advantage, together with taxon:family:en=Palm .
On top of the possibility of considering them as =broadleaved , there are many “leaf type”. Palm can be pinnate (feather), or palmate (fan), aside from simple or compound leaf in other trees. And there are many other aspects Glossary of leaf morphology - Wikipedia
For others’ reference, one of the listed method, trees=palm_trees is a hack from =orchard , although trees= was once suggested as a replacement by someone Key🪵 Difference between revisions - OpenStreetMap Wiki (taxon:en=Palm has been listed in Key🪵 Difference between revisions - OpenStreetMap Wiki some time ago)
It’s unfortunate wood= was deprecated entirely without fully specifying replacements, and reserved it for undetermined generic use. trees=*_trees is redundantly verbose, and may seem awkward in =tree singular. (ironically fits perfectly on landcover=trees compared to =wood )

2 Likes
ivanbranco (ivanbranco)February 23, 2024, 11:54am4
Personally I’m a fan of taxon=Arecaceae for palm trees.
I do think that tree mapping in OSM have a big margin of improvement at the moment. For example, we have many trees tagged with species=* missing leaf_type=* and leaf_cycle=*. I created a MapRoulette and a Wiki page for this but making this automated would be a big help. I proposed a new category for trees in the NSI. I see they are considering using Wikidata for fixing the localizated names problem. This would help in this situation since a user looking for “Palm” would get the Arecaceae preset suggested. @tordans made a similar proposal for iD.

2 Likes
mariotomoFebruary 23, 2024, 12:01pm5
IMO, the question here is if we want to be scientifically correct, or use the (misguided) common knowledge that palm leaves are neither needles nor broadleaves. Botanically, palms have leaves that are classified as broad leaves. This is not my opinion, it is a matter of fact.

I am not aware of palms that are outside Arecaceae family. Again as a matter of fact, Palmae Juss. is a synonym for Arecaceae Bercht. & J.Presl.

I can agree with you if you tell me that for most people there are plants that look like palms but aren’t palms. Since the judge of “it looks like a palm” is the observer, the judgment is subjective, and I am quite sure that no botanist will make the mistake to look at any Cycadaceae sp. or Strelitziaceae sp. and tell you it looks like a palm tree.

Back to my opinion, I suggest we use a tag like taxon:family=Arecaceae to mark palm trees. There are already 35k elements in our database marked this way.
