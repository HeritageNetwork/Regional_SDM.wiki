The following customizations are needed for running these SDM scripts on this projects server. They may also be useful for others:

* Change a default setting in MikTex so that packages are installed automatically
  1. open MiKTeX console
  1. choose "Stay in User Mode"
  1. Choose settings, choose "Always install missing packages on-the-fly"
  1. Exit

* Change the temp file location for RStudio because C: is too small
  1. create a file called ".Renviron"
  1. include in this file this line "TMPDIR = "E:/mobi_repo_tgh/rasTmp""
  1. Place this file in "C:\Users\yournamehere\Documents\R"

* Set PATH environments for MikTex and OSGeo4
  1. click search/magnifier in lower left corner
  1. type "PATH" (no quotes) in the window
  1. select "Edit Environment Variables for your account"  (might have to click on gear to make it appear)
  1. in upper window, select the line with "Path" on the left, choose "Edit..."
  1. Add "C:\OSGeo4W64\bin"  and "C:\Program Files\MiKTeX 2.9\miktex\bin\x64", separated by a semi-colon ";"
  1. OK, OK
  1. Close everything, log out of mobiprep, log back in.

* Set a link to env vars so you don't have space hogging duplicate copies in _data 
  (details forthcoming when we get a final resting place for envvars)