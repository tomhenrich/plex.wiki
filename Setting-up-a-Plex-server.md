This is intended to be a (relatively) simplified guide to setting up a Plex server of one's own. The [official Plex documentation](https://support.plex.tv/articles/200264746-quick-start-step-by-step-guides/) should be considered the source of truth, but the goal here is a streamlined overview.

## Requirements

### Hardware

At a minimum, you need a computer to run the Plex software (this will be called the Server) and hard drives to store your media files.  
I also recommend having these both on an [Uninterruptible Power Supply](https://www.google.com/search?safe=active&udm=28&q=ups) (UPS) to protect them against power failures.

#### Computer

* Should be left running 24/7 (assuming you want to be able to use Plex anytime)
* Needs to have a [reasonably strong enough processor](https://support.plex.tv/articles/201774043-what-kind-of-cpu-do-i-need-for-my-server/) to handle your usage
 
Technically Plex can run on a cheap Raspberry Pi, as long as every single file you have is 100% compatible with whatever devices will be playing media. If Plex needs to convert any content to match the capabilities of a player (called "transcoding"), you will need a CPU capable of doing that. The support article above outlines the requirements.

Most people run Plex on some kind of low-power mini PC like a Beelink (N100 or N150) or a "small form factor" PC like an HP EliteDesk Mini.


