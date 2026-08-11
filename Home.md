# Documentation email-client start parameter or mailto

This is an overview about the parameters to compose email with attachment for different Email-Client programs on linux.


Improvements to this document are welcome. Otherwise: maybe fork it, if I'm not active here anymore.

Date: 2026-08-11

<ins>My environment:</ins>

This document was primary written for the program `caja-sendto` [Caja Extensions Sendto](https://github.com/mate-desktop/caja-extensions/) in Desktop-Environment [MATE](https://www.mate-desktop.org), which uses glib/[GTK](https://gtk.org/).
So, maybe some of the problem characters are only valid for this environment. The "Caja Extensions Sendto" uses `g_spawn_command_line_async` to start a program. If you use a Terminal-emulator for testing instead: you maybe must escape also other characters: example $.



------

# Overview typical starts

Typical ways to compose email with attachment:

  - inserted by parameter `--compose --attach` (or similar)
  - inserted by `mailto:a@b.com?attach=/home/user/testfile&` (or similar) string as parameter
  - inserted by vendor custom variant of mailto ( thunderbird )


## Suggested solution to send multiple attachments

First, I want to summaries this document. This is my suggestion to attach files:

| program     | suggestion            | path type            | additional [%-encoding](https://en.wikipedia.org/wiki/Percent-encoding) needed |
|-------------|-----------------------|----------------------|--------------------------------------------------------------------------------|
| balsa       | parameter             | URI-Path
| claws-mail  | parameter             | absolute or URI-Path |
| sylpheed    | parameter             | absolute-Path
| kmail       | parameter             | absolute or URI-Path
| geary       | mailto:               | absolute-Path        | %-encode of the full (absolute) path
| thunderbird | mailto-vendor-variant | URI-Path             | %-encode of `,'"`
| evolution   | mailto:               | absolute-Path        | %-encode of the full (absolute) path


# Overview

| program      | by parameter  | by mailto           | vendor custom variant (like mailto) |
|--------------|---------------|---------------------|-------------------------------------|
| balsa        | yes (+Attach) | yes (+OneFileAttach)
| claws-mail   | yes (+Attach) | yes (+OneFileAttach)
| sylpheed     | yes (+Attach) | yes (-)
| kmail        | yes (+Attach) | yes (+Attach)
| geary        | no            | yes (+Attach)
| thunderbird  | no            | yes (-)             | yes (+Attach)
| evolution    | ?             | yes (+Attach)

<ins>Notes / Info to headlines:</ins>
- yes (+Attach) = also allow attachment
- yes (+OneFileAttach) = also allow attachment, but only one single file
- yes (-) = not allow attachment




# E-mail address


## Inserted by parameter

Email-Adress inserted by parameter.


| program     | parameter  |required | NULL | ""  | accept URI encoded |
|-------------|------------|---------|------|-----|--------------------|
| balsa       | -compose=  | no      | no   | yes | no  <sup>[1](#a1)</sup>
| balsa       | --compose  | no      | no   | yes | no  <sup>[1](#a1)</sup>
| balsa       | -m         | no      | no   | yes | no  <sup>[1](#a1)</sup>
| claws-mail  | --compose  | no      | yes  | no  | yes <sup>[3](#a3)</sup>
| claws-mail  | mailto:    |
| sylpheed    | --compose  | no      | yes  | yes | yes <sup>[3](#a3)</sup>
| sylpheed    | mailto:    |
| kmail       | --composer | no      | yes  | yes | no  <sup>[2](#a2)</sup>
| kmail       | mailto:    | -       | yes  | yes | yes
| geary       | mailto:    |
| thunderbird | mailto:    |
| thunderbird | _vendor-_  |
| thunderbird | _vendor-_ -remote ...|
| evolution   | mailto:    |

<ins>Notes / Info to headlines:</ins>
- headline: required: `--compose` is required to compose an Email with attachmen (= only adding parameter --attach , is not sufficient).
- headline: NULL = allow null: example `emailprogramm --compose --attach ...`
- headline: "" = allow "" = allow empty string : example:  `emailprogramm --compose "" --attach ... ` = Allow empty string emailadress.
- <b>1</b> = will be showed as inputed (= no changed to readable format) <a name="a1"></a>
- <b>2</b> = will be showed as empty emailadress <a name="a2"></a>
- <b>3</b> = escape of character ? needed (=> otherwise emailadress incomplete) ; or bedder alternative: do a full %-encoding <a name="a3"></a>
- <b>4</b> = thunderbird `-remote "xfeDoCommand(composeMessage,to='a@b.de' , ... )" (( example: `xfce4-compose-mail` uses this, and/or the other form )) <a name="a4"></a>
- vendor-mailto: thunderbird own vendor-variant of mailt: `--compose "to=..,attachment=.."` (vendor custom variant)


## Inserted by mailto

Email-Adress inserted by mailto:.

| program      | mailto: | mailto: %-encoded |
|--------------|---------|-------------------|
| Example      | a@b.net | a%40b.net
| balsa        | yes     | no
| claws-mail   | yes     | yes
| sylpheed     | yes     | yes
| kmail        | yes     | yes
| geary        | yes     | yes
| thunderbird  | yes     | yes
| thunderbird _vendor-_ | yes | yes (only single adress)
| evolution    | yes     | yes


<!-- Das ist nicht so relevent:
Rare exception:<br/>
This is all only valid for TO= :<br/>
 - OK: example: mailto:?to=a@b.net. The was tested here.<br/>
 - not tested: example: mailto:a@b.net. (= without to=) The was not tested here.<br/>
   E.g. with Kmail %-encoded (= mailto:a%40b.net) does not work correctly.<br/>
   defect: kmail mailto:"a a"<a%40b.net>?to=c%40dd.de<br/>
   OK: kmail mailto:'%22a a%22%3Ca%40b.net%3E'?to=c%40dd.de<br/>
   OK: kmail mailto:%22a%20a%22%3Ca%40b.net%3E?to=c%40dd.de<br/>
   E.g. with Evolution %-encoded (= mailto:a%40b.net) does not work correctly.<br/>
   OK: evolution mailto:'%22a%20a%22%3Ca%40b.net%3E'?to=c%40dd.de<br/>
   OK: evolution "mailto:%22a a%22%3Ca%40b.net%3E?to=c%40dd.de"<br/>
   OK: evolution mailto:%22a%20a%22%3Ca%40b.net%3E?to=c%40dd.de<br/>
--->

Email-Adress inserted by mailto: multipe adresses

| program      | multiple via to/cc/bcc=..        |
|--------------|----------------------------------|
| Example      | mailto:?to=a@b.net&to=c@d.net    |
| balsa        | yes
| claws-mail   | no
| sylpheed     | no
| kmail        | yes
| geary        | no
| thunderbird  | yes
| thunderbird _vendor-_ | (yes)<sup>[1](#a1)</sup>
| evolution    | yes

<ins>Notes / Info to headlines:</ins>
- <b>1</b> =  but not with %-encoded input. You must escape ' and , with \ before.

### Problem characters

| program      | mailto: problem characters | mailto: %-encoded problem characters | 
|--------------|----------------------------|--------------------------------------|
|              | 
| balsa        | ?       todo
| claws-mail   | ? ,     todo               |
| sylpheed     | ?       todo               |
| kmail        | todo
| geary        | space character            |
| thunderbird  | todo                       |
| thunderbird _vendor-_ | , ' <sup>[1](#a1)</sup>
| evolution    | 

<ins>Notes / Info to headlines:</ins>
- <b>1</b> =  When inserting multiples: So not use %-encoded input. You must escape ' and , with \ before.

## Inserted by parameter

Email-Adress inserted by parameter.

| program      | problem characters         | %-encoded problem characters         | 
|--------------|----------------------------|--------------------------------------|
|              | 
| balsa        | todo
| claws-mail   | ?  , <sup>[1](#b1)</sup> todo              | , <sup>[1](#b1)</sup>
| sylpheed     | ?        todo              |
| kmail        | todo
| geary        | not supported by parameter
| thunderbird* | ' " ?                      | , <sup>[1](#b1)</sup>
| evolution    | not supported by parameter

<ins>Notes / Info to headlines:</ins>
- * thunderbird = only in vendor own variant
- <b>1</b> , can used to add multiple E-mail addresss <a name="b1"></a>

---------------------------------
---------------------------------------------------------------------------------------------

# Attachment

<ins>Notes / Info to headlines</ins>

|             |                   |                           |
|-------------|-------------------|---------------------------|
|Normal path  |                   | e.g. /home/user/test file
|Normal path  |as full %-encoding | e.g. %2Fhome%2Fuser%2Ftest%20file
|URI path     |                   | e.g. file:///home/user/test%20file
|URI path <sup>[1](#c1)</sup> |as full %-encoding | e.g. file%3A%2F%2F%2Fhome%2Fuser%2Ftest%20file

- todo = not tested
- headline: normal as full %-encoding = `g_uri_escape_string ( g_filename_from_uri ( uri_input_string)  ) `


## Overview

Overview abput possible parameter's or mailto.

| program     | parameter |
|-------------|-----------|
| balsa       | --attach=
| balsa       | --attach 
| balsa       | -a 
| balsa       | -m mailto: ( only a single file possible )
| claws-mail  | --attach 
| claws-mail  | --compose mailto: ( only a single file possible )
| sylpheed    | --attach 
| sylpheed    | --attachment 
| sylpheed    | NO: mailto: not for attachment
| kmail       | --attach 
| kmail       | --attach=
| kmail       | mailto:
| geary       | mailto:
| thunderbird | --compose `"to=..,attachment=.."` (vendor custom variant)
| thunderbird | -remote ... (vendor custom variant)
| evolution   | mailto:






## Inserted by parameter

| program     | normal | uri    |
|-------------|--------|--------|
| balsa       | no     | yes
| claws-mail  | yes    | yes
| sylpheed    | yes    | no
| kmail       | yes    | yes
| geary       | no support of parameters for attachment (?)
| thunderbird | no support of parameters for attachment (?)
| evolution   | no support of parameters for attachment (?)

<ins>Notes / Info to headlines:</ins>
- headline: Normal path = e.g. /home/user/test file
- headline: URI path = e.g. file:///home/user/test%20file


### Insert style for multiple files

Attachment by parameter can be insert in two different styles (is unimportant).

| program     | style --attach file1 --attach file2 <sup>[1](#c1)</sup> | style --attach file1 file2 <sup>[2](#c2)</sup> |
|-------------|---------------------------------------------------------|------------------------------------------------|
| balsa       | yes                                                     | no
| claws-mail  | yes                                                     | yes
| sylpheed    | yes                                                     | yes
| kmail       | yes                                                     | yes

<ins>Notes / Info to headlines:</ins>
- <b>1</b> headline: Example ` --attach "/home/user/file1" --attach "/home/user/file2"` <a name="c1"></a>
- <b>2</b> headline: Example ` --attach "/home/user/file1" "/home/user/file2"` <a name="c2"></a>







## Inserted by mailto* (or vendor variant)

Example: email-prgramm mailto:a@b.com?attachment=%2Fhome%2Fuser%2Fcaja-sendto%2Ftestdateien%2Fabc

### Absolute path

These programms accept normal = absolute pathes.

| program       | normal                               | special character problems |
|---------------|--------------------------------------|----------------------------|
| Example       | /test file                           |
| balsa         | only single file <sup>[1](#d1)</sup> | &
| claws-mail    | only single file <sup>[2](#d2)</sup> | &
| sylpheed      | - 
| kmail         | yes                                  | &=<sup>[1](#d5)</sup>
| geary         | yes                                  | & % "
| thunderbird   | -
| thunderbird*  | (yes)*                               | , ' " (no Fix known)
| evolution     | yes                                  | & % <sup>[5](#d6)</sup>

* thunderbird = only in vendor own variant

### Absolute path as full %-encoding

These programms accept normal = absolute pathes, in a full %-encoding.

| program       | normal as full %-encoding            | special character problems |
|---------------|--------------------------------------|----------------------------|
| Example       | %2Ftest%20file
| balsa         | only single file <sup>[1](#d1)</sup> | (maybe OK / not fully tested)
| claws-mail    | only single file <sup>[2](#d2)</sup> | (maybe OK / not fully tested)
| sylpheed      | - 
| kmail         | yes                                  | &=<sup>[5](#d5)</sup>
| geary         | all ok
| thunderbird   | -
| thunderbird*  | only for single file, with extra handle <sup>[10](#d10)</sup>
| evolution     | all ok

* thunderbird = only in vendor own variant

### URI ( = file:// path )

URI means here, that a few reserved characters (e.g.: & ? #) are not %-encoded.

Special character problems in URI are normaly only these not converted characters. These can be fixed by also converting to %-encoding.

| program       | uri                | uri: special character problems | g_uri_escape_string ( uri )             | experimental: full %-encoding (( with prefix file%3A%2F%2F%2F (=file://))) |
|---------------|--------------------------------|---------------------|-----------------------------------------|-----------------------------------------
| Example       | file:///test%20file            |                     | file%3A%2F%2F%2Ftest%2520file           | file%3A%2F%2F%2Ftest%20file
| note          |                                |                     | all % will by converted to %25 here     |
| balsa         | no
| claws-mail    | only 1 file<sup>[2](#d2)</sup> | &                   | no
| sylpheed      | - 
| kmail         | yes| &=<sup>[4](#d4)</sup> ? # % <sup>[3](#d3)</sup> | yes, but still: &= <sup>[4](#d4)</sup>  | no
| geary         | yes                            | & ? % # '           | yes                                     | no
| thunderbird   | -
| thunderbird*  | (yes)*         | , <sup>[8](#d8)</sup> " sometimes ' <sup>[9](#d9)</sup> | only for single file, with extra handle <sup>[10](#d10)</sup> | only for single file, with extra handle [10]
| evolution     | yes| & ? % <sup>[6](#d6)</sup> # <sup>[7](#d7)</sup> | yes                                     | ? % <sup>[5](#d5)</sup> #

* thunderbird = only in vendor own variant

<ins>Notes / Info to headlines:</ins>
- `g_uri_escape_string ( uri )` = this means: some characters are %-endoded a second time
- todo = not tested
- <b>1</b>: balsa:
  - only one single file possible ; must be confirmed in balsa again (in a file-Selection dialog);
  - Example: balsa -m mailto:a@w.de?attach=/home/user/testfile
  - Fix: %-encoding possible (e.g. for &)<a name="d1"></a>
- <b>2</b>: claws:
  - only one single file possible ; Info Dialog in claws<a name="d2"></a>
- <b>3</b>: kmail: ? # %
  - % only with string, which looks like a [%-encoding-sequence](https://en.wikipedia.org/wiki/Percent-encoding), e.g.: %20 or %7C ; example problem file: `percentOf%7ColumnsInFilename`:
  - Not working is: Tried to fix with an addational (=second* time) uri-encode (fully, without reservered), does not help for kmail.<a name="d4"></a>
- <b>4</b>: kmail: special problem: example problem file: `test&=file` or `test&xxx=file`: Both characters `&`and `=` in this order (!), is the problem. That problem exists in normal and uri (=file://) pathes. See [Bug-Report](https://bugs.kde.org/show_bug.cgi?id=521622).
  - Fix is: URI-Encode:  % => %25 ; The total filename looks like: `...attach="/home/user/test%2526%253Dfile"` (alternative: `%26%253D"` or `%2526%3D"`)
  - Don't work here: `g_filename_from_uri (...) => g_uri_escape_string (...) ` . This will make a full complete Percent-encoding String (= but this time as a uri-encoding without any reserved characters) .<a name="d5"></a>
- <b>5</b>: evolution: & % ( note for normal path only: % only with string, which looks like a [%-encoding-sequence](https://en.wikipedia.org/wiki/Percent-encoding), e.g.: %20 ) ;
  - Problem example: Filename with %20 inside. E.g. filename with %-inside: 'percentOf%7ColumnsInFilename' => will be interpreded as 'percentOf|olumnsInFilename' (but this file does not exists)
  - Fix is: URI-Encode:  % => %25 and & => %26 ;
  - Fix is (alternative):  This will make a full complete Percent-encoding String (( The URI from before has some reserved characters, which was not converted ; that was the problem here)) . `g_filename_from_uri (...) => g_uri_escape_string (...) ` .<a name="d6"></a>
- <b>6</b>: evolution: % ( note for uri path only: % will be everytime interpreted as a [%-encoding-sequence](https://en.wikipedia.org/wiki/Percent-encoding), e.g.: %20), also when not possible, and will fail e.g. for file: 'test%file') ;
  - Fix is: URI-Encode some chars:  % => %25 and & => %26 ( it looks like, it doesn't, if you make double %encoding: also the already %-encoded could be endcoded, without problems (like %20 => to %2520));<a name="d7"></a>
- <b>7</b>: evolution: ? #
  - Fix is: g_uri_escape_string ( uri ) = Do an addational (=second* time) uri-encode(= but this time as a uri-encoding without any reserved characters). Example: a#b => a%23b => a%2523b. It looks a bit strange, but it is working.
  - Fix is (alternative, bedder): `g_filename_from_uri (...) => g_uri_escape_string (...) ` . This will make a full complete Percent-encoding String (= but this time as a uri-encoding without any reserved characters) .<a name="d8"></a>
- <b>8</b>: thunderbird: Problem with `,`
  Example with filename: "a,b": Is correct working:
    - `"to='a@b.com',attachment='file:///home/user/a%2Cb'"` or
    - `"to='a@b.com',attachment='file:///home%2Fuser%2Fa%2Cb'"`
    <a name="d8"></a>
    Sometimes alternative an escape with slash (`\`) may work:
     - via QT it seems to work.
     - via GLib not tested. TODO.
     - via Mate-Terminal not working.
- <b>9</b>: thunderbird: Problem are filename which ends with '. This file, and the followed-up files are not attached.
  - Exception: Adding this problem file as the last file will work correctly.
  - Fix: replace ' with %27<a name="d9"></a>
  - Example for , (filename: "a,b"):
    - Not Working: `"to='a@b.com',attachment='file:///home/user/a%2CDb'"`
    - Working: `"to='a@b.com',attachment='file:///home%2Fuser%2Fa%2Cb'"`
- <b>10</b>: thunderbird: This is only working for a single file.
  Important: skip the outer single quotes.
  - Example: `"attach=%2Fhome%2Fuser%2Ftest%20file"`.
  Problematic character is: `,` (and maybe also `"`)
  - With normal Path: you can not send any filename with `,` inside.
  - With URI-Path: you must escape `,` (=>to %2C) before full %-encoding:  This results in total `,` will be `%252C` (this works).<a name="d10"></a>

### mailto: parameter names
| program        | parameter |
|----------------|-----------|
| balsa          | mailto:a@b.de?attach=
| balsa          | mailto:a@b.de?attachment=
| claws-mail <sup>[1](#e1)</sup> | mailto:a@b.de?attach=
| sylpheed       | no attachment via mailto
| kmail          | mailto:a@b.de?attach=
| kmail          | mailto:a@b.de?attachment=
| geary          | mailto:a@b.de?attach=
| geary          | mailto:a@b.de?attachment=
| thunderbird    | no attachment, but has vendor own variant: "to='a@b.com',attachment='file:///home/user/testfile1, ... '"
| thunderbird    | no attachment, but has vendor own variant: "to='a@b.com',attachment=file:///home/user/only_a_single_file_possible_here"
| evolution      | mailto:a@b.de?attach=
| evolution      | mailto:a@b.de?attachment=

<ins>Notes / Info to headlines:</ins>
- <b>1</b> = claws-mail :  mailto with alert = show extra dialog, that a file was added <a name="e1"></a>

<ins>Thunderbird Examples:</ins>
 - `thunderbird --compose "to=..,attachment='...,...'"`
 - `thunderbird -compose "to=..,attachment='...,...'"`
 - `thunderbird -compose "to='a@b.com',body='text',attachment='file:///home/user/testfile1,file:///home/user/testfile2'"`
 - `thunderbird -compose "to='a@b.com',body='text',attachment=file:///home/user/testfile1"` ( without inner single quote is only a single file possible to attach)
 - `thunderbird --compose "to='',cc='',bcc='',attachment='/home/user/def,/home/user/abc'" ` (for multiple files)




## where is `mailto:a@b.com?attach='/...X'&....='/...Y'`, with absolute filepath (=non URI) possible?

A short summerize.

`mailto:a@b.com?attach='/home/user/first file name'&attach='/home/user/second file name'&`

| program     | possible    | comment |
|-------------|-------------|---------|
| balsa       | (no)        | not possible (only for a single file possible ; has a confirm dialog  )
| claws-mail  | (no)        | not possible (only for a single file possible ; has a notice dialog <sup>[1](#f1)</sup> )
| sylpheed    | no          | not possible
| kmail       | not full ok | character `%` has problem <sup>[2](#f2)</sup> and also the character order `&` ... `=`
| geary       | todo
| thunderbird | ((no))      | (only vendor own variant possible ; normal mailto: no attachment possible)
| evolution   | ok          | but needs a full [%-encoding](https://en.wikipedia.org/wiki/Percent-encoding)


<ins>Notes / Info to headlines:</ins>
- <b>1</b> = claws-mail :  mailto with alert = show extra dialog, with text like: "... a file was attach, please check..."<a name="f1"></a>
- <b>2</b> = kmail: filename with % inside have problems:
  - with strings, which looks like a [%-encoding-sequence](https://en.wikipedia.org/wiki/Percent-encoding), e.g.: %20 ;
  - no fix currently known: replace with URI-Encoded %25 does not helped <a name="f2"></a>
  - Problem with &= see [Bugreport](https://bugs.kde.org/show_bug.cgi?id=521622)



<!--
escape ' => %27 if not already escaped



| program | /home/user/testfile | file:///home/user/testfile
-->




------


# Other programs, which does the same

- xdg-utils :<br/>
From flatpak-project ;  <br/>
https://github.com/flatpak/flatpak-xdg-utils ;  <br/>
src/xdg-email.c ; <br/>
This is currently used by GNOME, and also react as mailto: - link handler (e.g. in Web-Browser).<br/>
Support for Thunderbird attachment was removed, due to a vulnaribale in Web-Browsing context ( bugreports [1](https://github.com/flatpak/xdg-desktop-portal-gtk/pull/447) [2](https://gitlab.gnome.org/GNOME/nautilus/-/issues/2431) ).

- xdg-email :<br/>
From xdg-utils by freedesktop.org ;  <br/>
Position local: /usr/bin/xdg-email ;  <br/>
https://gitlab.freedesktop.org/xdg/xdg-utils/ <br/>
A Shell Script for all desktop enviroments. Creates a mailto-String. with an extra handle for thunderbird. <br/>
When you start it with a mailto string: You can send ONLY one single attachment. <br/>
When you start it with --attach parameter: You can send multiple attachments.<br/>

- xfce4-compose-mail :<br/>
From xfce ; <br/>
Position local: /usr/share/xfce4/xfce4-compose-mail ; <br/>
Python-Script: https://gitlab.xfce.org/xfce/xfce4-settings/-/blob/master/dialogs/mime-settings/helpers/xfce4-compose-mail?ref_type=heads <br/>
[raw file link](https://gitlab.xfce.org/xfce/xfce4-settings/-/raw/master/dialogs/mime-settings/helpers/xfce4-compose-mail?ref_type=heads)

- kde filemanager dolphin plugin </br>
How to use: Activate it in dolphin setting. Then: right mouse click on a file -> share -> send by Email<br/>
Sourcecode:<br/>
https://invent.kde.org/frameworks/purpose/-/blob/master/src/plugins/email/emailplugin.cpp?ref_type=heads<br/>
https://invent.kde.org/frameworks/kio/-/blob/master/src/gui/kemailclientlauncherjob.cpp


- mate caja caja-sendto (selflink): <br/>
This document is written for this project: [Caja Extensions Sendto](https://github.com/mate-desktop/caja-extensions/) from Desktop-Enviroment [MATE](https://www.mate-desktop.org)
How to use: `caja-sendto /home/user/file1 /home/user/file2`<br/>



<ins>xdg-email test:</ins>

Test: ":{mailto:?attach=/home/user/testfile1.txt&attach=/home/user/test%5Ffile%5F2.txt}"

| program | single file | multiple files |
|---------|-------------|----------------|
| balsa             | y | n
| claws-mail        | y | n
| sylpheed          | n | n
| kmail             | y | y
| geary             | y | y
| thunderbird       | y | y
| evolution         | y | y

### sourcecode mailto

Relevant Email-Clients sourcecode of mailto implemention.

| program              | file                          | function |
|----------------------|-------------------------------|----------|
|Evolution             | [src/composer/e-msg-composer.c](https://gitlab.gnome.org/GNOME/evolution/-/blob/master/src/composer/e-msg-composer.c?ref_type=heads) | handle_mailto() in [line 5755](https://gitlab.gnome.org/GNOME/evolution/-/blob/master/src/composer/e-msg-composer.c?ref_type=heads#L5755)
|~~in the past:Kmail~~ | ~~src/kmkernel.cpp~~          | ~~handle_mailto()~~ |
|Kmail                 | [src/commandlineinfo.cpp](https://invent.kde.org/pim/kmail/-/blob/master/src/commandlineinfo.cpp?ref_type=heads)   | CommandLineInfo::parseCommandLine() in [line 162](https://invent.kde.org/pim/kmail/-/blob/master/src/commandlineinfo.cpp?ref_type=heads#L162) |
|Kmail                 | [pim messagecore stringutil.cpp](https://invent.kde.org/pim/messagelib/-/blob/master/messagecore/src/utils/stringutil.cpp?ref_type=heads)   | messagecore/src/utils/stringutil parseMailtoUrl() |

-----

# Tested with


<ins>Test enviroment:</ins>

- Tested on OS Debian 13
- Balsa email client 2.6.4
- Claws Mail version 4.3.1
- Sylpheed version 3.8.0beta1
- kmail2 6.3.3 (24.12.3)
- geary 46.0



## Setup email-clients to test

For most Email-Clients: No real existing email-account is needed in the email-client programs.
Just simple insert any random / non-existing data for user-name/E-mail address/domain:

In *Balsa*: insert any data you want (name, E-mail address, server). Step 3: click: verify locations.

In *Claws*:
 - In step 1: insert any data you want (name, E-mail address).
 - In step 2: select server-typ (drop-Down menu): "local Mbox file" ( instead of "pop3"/"imap")

In *Sylpheed*: insert any data you want (name, E-mail address, server).

In *Kmail*: no account setup needed, for testing.

In *Geary*: Full working online (once) setup required, for testing.
After closing Geary, do start the test too fast: If Geary was exit (= not visible anymore), it needs 5 Seconds to be really fully closed. You need to wait this time before doing the next test (or simple do not close Geary while doing multiple tests).

In *Thunderbird*:
 - insert any data you want (name, E-mail address),
 - click on *configure manually* (a blue text-link) and scroll down, and
 - click on *Advanced config* (a blue text-link).

In *Evolution*: no account setup needed, for testing.

---

## Example commands

|         |         |
|---------|---------|
| balsa   | --compose='a@b.net' --attach="file:///home/user/testfile1" --attach="file:///home/user/test%20space%20file2" |
| claws-mail  | --compose 'a%40b.net' --attach "file:///home/user/testfile1" "file:///home/user/test%20space%20file2" |
| sylpheed  | --compose 'a%40b.net' --attach '/home/user/testfile1' '/home/user/test space file2' |
| geary | "mailto:a%40b.net?attach=file%3A%2F%2F%2Fhome%2Fuser%2Ftestfile1&attach=file%3A%2F%2F%2Fhome%2Ftest%2520space%2520file2"
| thunderbird | -compose "to='a@b.net',attachment='file:///home/user/testfile1,file:///home/user/test%20space%20file2'" |
| evolution  | mailto:'a%40b.net'?attach="file%3A%2F%2F%2Fhome%2Fuser%2Ftestfile1"&attach="file%3A%2F%2F%2Fhome%2Ftest%2520space%2520file2" |
| evolution  | "mailto:a%40b.net?attach=file%3A%2F%2F%2Fhome%2Fuser%2Ftestfile1&attach=file%3A%2F%2F%2Fhome%2Ftest%2520space%2520file2" |

---

## Test data

<ins>Test E-mail address:</ins>

I've tested with these email-adresses.

Test-Strings for E-mail address:
- `"John Doe O'Reily" <john.doe@example.com>`
- `"john o'reily"@example.com` . General this is a valid e-mail-address, but not very
common. I think there are also mostly forbidden by the email-provider (( or maybe
produce other problems )). Anyway.


```
testmailadress re !	# 	$ 	& 	'  ( 	) 	* 	+ 	, a.test reserverc chars ! 	# 	$ 	& 	' 	( 	) 	* 	+ 	, 	 	: 	; 	= 	? 	@ 	[ 	].test test ␣ 	" 	% 	- 	. 	< 	> 	\ 	^ 	_ 	` 	{ 	| 	} 	~ 	£ 	€ test.txt uu 汉语; traditional Chinese: 漢語; pinyin: Hànyǔ,[a] written: 中文; .txt
```

Other ideas to test ( not tested currently ):

```
"John Doe O'Reily" <john.doe@example.com>
```

```
"O'Reily, John Doe" <john.doe@example.com>
```

<ins>Test-files create:</ins>

I've tested with these filenames.

<details>
<summary>Details: (click to open)</summary>

```
a 25%25mak
a"
a%3Fb
a%20dd
a%25b
a&
a'
a,
a$b
a¹b
a%a
a'a
aäo
a!b
a#b
a%b
a&b
a'b
a+b
a,b
a:b
a;b
a<b
a=b
a=b (4. copie)
a>b
a?b
a?b (5. copie)
a@b
a[b
a\b
a\b (7. copie)
a]b
a~b
a*b c
abc
a(b d
a)b e
a*b (copie)
a?b X. copie
a'c
a' d
a" copie
a' (copie)A-Za-z0-9.!#$%&'*+-\=?^_`{|}
a niño b
a?o
a chars empty
a chars empty2
c%25c
d&%25d
def
reserverc chars ! 	# 	$ 	& 	' 	( 	) 	* 	+ 	, 	 	: 	; 	= 	? 	@ 	[ 	].test
===> this is in URI: reserverc%20chars%20!%20%09%23%20%09$%20%09&%20%09'%20%09(%20%09)%20%09*%20%09+%20%09,%20%09%20%09:%20%09;%20%09=%20%09%3F%20%09@%20%09%5B%20%09%5D.test
test ␣ 	" 	% 	- 	. 	< 	> 	\ 	^ 	_ 	` 	{ 	| 	} 	~ 	£ 	€ test.txt
===> this is in URI: test%20␣%20%09%22%20%09%25%20%09-%20%09.%20%09%3C%20%09%3E%20%09%5C%20%09%5E%20%09_%20%09%60%20%09%7B%20%09%7C%20%09%7D%20%09~%20%09£%20%09€%20test.txt
uu 汉语; traditional Chinese: 漢語; pinyin: Hànyǔ,[a] written: 中文; .txt
w&=w
```

</details>

<ins>Test-files create shell-script:</ins>

<details>
<summary>Details: (click to open)</summary>

```
#!/bin/bash

# testfiles

# escape needed for chars '
# replace it with '\''

mkdir testfiles
cd testfiles
touch 'a 25%25mak';
touch 'a"';
touch 'a%3Fb';
touch 'a%20dd';
touch 'a%25b';
touch 'a&';
touch 'a'\''';
touch 'a,';
touch 'a$b';
touch 'a¹b';
touch 'a%a';
touch 'a'\''a';
touch 'aäo';
touch 'a!b';
touch 'a#b';
touch 'a%b';
touch 'a&b';
touch 'a'\''b';
touch 'a+b';
touch 'a,b';
touch 'a:b';
touch 'a;b';
touch 'a<b';
touch 'a=b';
touch 'a=b (4. copie)';
touch 'a>b';
touch 'a?b';
touch 'a?b (5. copie)';
touch 'a@b';
touch 'a[b';
touch 'a\b';
touch 'a\b (7. copie)';
touch 'a]b';
touch 'a~b';
touch 'a*b c';
touch 'abc';
touch 'a(b d';
touch 'a)b e';
touch 'a*b (copie)';
touch 'a?b X. copie';
touch 'a'\''c';
touch 'a'\'' d';
touch 'a" copie'
touch 'a'\'' (copie)A-Za-z0-9.!#$%&'\''*+-\=?^_`{|}';
touch 'a niño b';
touch 'a?o';
touch 'a chars empty';
touch 'a chars empty2';
touch 'c%25c';
touch 'd&%25d';
touch 'def';
touch 'reserverc chars ! 	# 	$ 	& 	'\'' 	( 	) 	* 	+ 	, 	 	: 	; 	= 	? 	@ 	[ 	].test';
touch 'test ␣ 	" 	% 	- 	. 	< 	> 	\ 	^ 	_ 	` 	{ 	| 	} 	~ 	£ 	€ test.txt';
touch 'uu 汉语; traditional Chinese: 漢語; pinyin: Hànyǔ,[a] written: 中文; .txt';
touch 'w&=w'
```

</details>

<!--- !!!! WARNING: -->
<!--- !!!! WARNING: Content here afterward are maybe not visible, due to a render Error after tag details  !!!! -->
<!--- !!!! WARNING: -->
