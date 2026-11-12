This is intended to be a (relatively) simplified guide to setting up a Plex server of one's own. The [official Plex documentation](https://support.plex.tv/articles/200264746-quick-start-step-by-step-guides/) should be considered the source of truth, but the goal here is a streamlined overview.

## Requirements

### Hardware

At a minimum, you need a **computer** to run Plex (this will be called the Server) and **hard drives** to store your media files.  
I *strongly* recommend having everything on an [Uninterruptible Power Supply](https://www.google.com/search?safe=active&udm=28&q=ups) (UPS) to protect them against sudden power failures.

#### Computer

* Should be left running 24/7 (assuming you want to be able to use Plex anytime)
* Needs to have a [reasonably strong enough processor](https://support.plex.tv/articles/201774043-what-kind-of-cpu-do-i-need-for-my-server/) to handle your usage
 
Technically Plex can run on a cheap Raspberry Pi, as long as every single file you have is 100% compatible with whatever devices will be playing media. If Plex needs to convert any content to match the capabilities of a player (called "transcoding"), you will need a CPU capable of doing that. The support article above outlines the requirements.

Most people run Plex on some kind of low-power mini PC like a Beelink (N100 or N150) or a "small form factor" PC like an HP EliteDesk Mini.

#### Storage

You will need somewhere to keep whatever media files you want Plex to organize. What you use will depend on how much content you expect to have (how many files), what quality you want to store it at (how big are the files), and your budget (how rich are you). You can always upgrade this over time.

An easy way to start is a single external hard drive connected via USB to your server. People with larger libraries often upgrade to Network Attached Storage (NAS) or Desktop Attached Storage (DAS) options which consolidate multiple drives into a single enclosure.

### Software

#### Required:
* [Plex Media Server](https://www.plex.tv/media-server-downloads/)
* Some way of getting media files on your computer
  * For copying DVDs/Blu-rays, I recommend [MakeMKV](https://www.makemkv.com) – free "while in beta" (which has been the case for years) or a ~$60 lifetime license
  * Other methods of *cough cough* acquiring media are not covered in this guide

#### Recommended:
* [MKVToolNixGUI](https://mkvtoolnix.download/downloads.html) lets you edit metadata for MKV files and control which audio and subtitle tracks are included in the file