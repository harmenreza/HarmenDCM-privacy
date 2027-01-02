# HarmenDCM privacy policy

Last updated: 2 January 2027

HarmenDCM is a viewer for medical images (DICOM). It runs on your own computer.

## What HarmenDCM collects

Nothing. HarmenDCM has no account, no advertising and no usage tracking. Its author receives no images, no patient
details, no measurements and no information about how the program is used.

## What stays on your computer

- **Images you add to the library** are copied into the library folder on your computer (by default "HarmenDCM
  Library" in your user folder). You choose the folder in File > Settings, and you can delete it at any time.
- **Measurements, saved 3D views and settings** are stored on your computer, with the library or in your Windows
  user settings.
- **Pictures and folders you only open** are read from where they are and are not copied.
- **A ZIP file you only open** is unpacked into a working folder on your computer so that it can be shown. HarmenDCM removes that folder when the study is closed, and clears anything left there the next time it starts.

Images and patient details are not encrypted by HarmenDCM. Protect them the way you protect other patient data on
that computer, for example with disk encryption and a locked account.

## Connections HarmenDCM makes

HarmenDCM makes these connections, and no others:

- **The PACS tab** shows the website whose address you enter in File > Settings, using the Microsoft Edge WebView2
  component of Windows. You sign in on that website yourself. HarmenDCM does not read, store or send your username
  or password; WebView2 may keep you signed in on your computer, as a browser does. What that website collects is
  governed by its own policy and by Microsoft's privacy statement for WebView2.
- **Downloads from that website** are saved on your computer and, if you choose, added to the library.
- **Update notice (Microsoft Store version only).** When HarmenDCM starts, and a few times a day while it stays
  open, it asks the Microsoft Store, through Windows, whether a newer version is available, and says so in a line at
  the top of its window. HarmenDCM sends nothing about you or your studies with that question; what Windows and the
  Store exchange is governed by Microsoft's privacy statement. You can switch this off under Help > "Tell me when an
  update is available".

HarmenDCM sends no images or patient data to any website. It does not upload anything to a PACS.

## Anonymised copies

"Export anonymised copy" writes a new file with identifying fields removed or replaced. Text burned into the image
itself is not removed. Check an anonymised file before sharing it.

## Not a medical device

HarmenDCM is not a certified medical device and is not intended as the only viewer for primary diagnosis.

## Contact

Questions about this policy can be sent through the support contact shown on HarmenDCM's page in the Microsoft
Store, or raised as an issue on this repository.
