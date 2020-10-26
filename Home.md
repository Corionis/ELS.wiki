![ELS logo](https://github.com/GrokSoft/ELS/blob/master/artifacts/images/els-logo-98px.jpg)

# ELS : Entertainment Library Synchronizer
ELSE is a media back-up tool that synchronizes a set of hard drive(s) with another set of hard
drive(s) where the locations of files are different on the two sets. Hard drive combinations
do not have to match.

## Features
 * Handles movies, television shows with season subdirectories, musc with artists and albums, etc.
 * Supports any mix of storage devices of different sizes.
 * Will add new files to an existing movie or TV show if space is available.
 * Multiple targets may be defined for a given library, e.g. Movies. As one reaches the defined minimum
   available space the next target will be used (automatic roll-over).
 * Optionally generates a What's New text file of what items were copied.
 * Optionally generates a Mismatches text file of the detailed differences between the publisher and subscriber.
 * Stand-alone and client/server modes of operation are supported.
 * May be scheduled using the operating system's tool, e.g. Windows Task Scheduler or Linux cron.
 * An interactive terminal is available for both publisher and subscriber.
 * Runs on Windows, Linux and Mac.
 * Standard SFTP may interactively connect to ELS when in listener mode.

|Wiki Page                                       |                                                      |
|------------------------------------------------|------------------------------------------------------|
|[Command-Line How-To](Command-Line-How-To)      | Describes the various command-line options.          |
|[Communications How-To](Communications-How-To)  | Describes the use of ELS over a LAN or the Internet. |
|[Developer Notes](Developer-Notes)              | Notes for developers extended or modifying ELS.      |
|[Downloads](Downloads)                          | Requirements and downloads.                          |
|[ELS Plex Generator Utility](ELS-Plex-Generator-Utility)                    | Add-on utility for [Plex Media Server](https://www.plex.tv).                 |
|[JSON Structure](JSON-Structure)                | Structure and definition of library and target JSON  |
|[Modes of Operation](Modes-of-Operation)        | Describes the two different ways to run ELS.         |
