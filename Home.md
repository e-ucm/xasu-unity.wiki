# Introduction

Welcome to the Xasu, xAPI Analytics Supplier, documentation! In this Wiki you will find resources to use Xasu in your Unity project to enable xAPI. 

Xasu is a xAPI Tracker implemented as a Unity package that manages xAPI traces and sends them to LRSs, local files or remote backup hosts. Before starting using Xasu we strongly recommend to check the xAPI documentation to get a basic knowledge about xAPI, LRS, traces, profiles and the cmi5 protocol. You might not need to deeply understand xAPI, but basic knowledge of the traces and architecture is recommended. Xasu will provide you with a High-Level interface for tracing serious games actions like element interactions, choices or progress report; and for tracing cmi5 actions.

Here you can find some recommended reading about xAPI and cmi5:

* xAPI overview: https://xapi.com/overview/
* xAPI LRS overview: https://xapi.com/learning-record-store/
* xAPI full specification and documentation: https://github.com/adlnet/xAPI-Spec
* Cmi5 overview: https://xapi.com/cmi5/
* Cmi5 specification: https://aicc.github.io/CMI-5_Spec_Current/
# Documentation structure

* Documentation Home Page (this page)
* [The "Super" in Xasu](https://github.com/e-ucm/xasu/blob/main/README.md#the-super-in-xasu)
* [Quick Start](https://github.com/e-ucm/xasu/blob/main/README.md#quick-start)
  * Installation
  * Minimal tracker configuration
  * Including Xasu in your scene
  * Sending your first xAPI trace
  * Finalizing the tracker
* Xasu Features
  * Working Modes
    * Online mode
      * Fallback
    * Local mode
    * Backup mode
  * Authorization protocols
    * No authorization
    * Basic authorization
    * OAuth 1.0 protocol
    * OAuth 2.0 protocol
      * Login with Client Flow
      * Use Resource-Owned Password Credentials
  * Cmi5 protocol
  * Partial traces
  * Network check
* Sending Traces with Xasu
  * Using the High-Level API
  * Using the TinCan.NET API
  * Parameters autocompleted by Xasu
* Cmi5 Usage in Xasu
  * How does cmi5 work in Xasu?
  * Enabling cmi5 in the configuration file
  * Sending cmi5 xAPI traces
    * cmi5 defined statements
    * cmi5 allowed statements
    * Using cmi5 High-Level API
  * Creating the game installer for Windows
  * Creating the cmi5 package
    * Native platforms: Windows, Mac, Linux, Android and iOS
    * WebGL platform
* Important links
* Contributing
* License