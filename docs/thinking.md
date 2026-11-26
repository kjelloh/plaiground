# plaiground thinking

I find that thinking by writing helps me focus on my goals and what may be done to get there.

* [sessions](../session/index.md)
* [chimes](../chime/index.md)
* [Notes](../note/index.md) 

## 20261126

It seems I have not yet exposed the 'to_site' scripts I have developed to locally generate GitHub Pages as a seperate 'gem' thingy?

I today chose to use to_site developed at session/0dd1a71d as 'the thing'.

* See [Github plaiground/session/0dd1a71d to_site scripts](https://github.com/kjelloh/plaiground/tree/main/session/0dd1a71d/to_site)
* Used at [Github itfied/itfied_github_pages to_site scripts](https://github.com/itfied/itfied_github_pages/tree/main/to_site)

## 20261106

Ok, so these AI sessions kind-of work I think.

Now I wonder how I shall navigate Claude to put together a production ready cratchit book keeping app from the parts I have developed in sessions?


## 20261016

I have now initiated session 62c6984e [Consider vibe coded book keeping app cratchit take 1?](../session/62c6984e/session.md) to vibe code on my book keeping app cratchit.

* Should I go for the 'full' $200 Claude code for one month to see what all the fuzz is about?

I also initiated session 771ae935 1. [Consider how to have a github push trigger social media postings - take 1?](../session/771ae935/session.md) to have my github pushes trigger social media publishing. So I can 'chime in' with my daily writings and creations?

## 20261004

I now want to tweak the creation of chime,note,todo etc. ANd also tweak the eml-to-chime process.

* I want the init_new to use a .longer hash for its 'cas' identifier.
* I want an eml-to-mail uning 'init_new mail \<subject\>'
* I want an opt-in mail-to-chime (or whatever we want to create from existing heading-cas 'mail' things)

It also seems I need a name for what init_new actually creates?

* For now init_new takes a label and a heading text
* And it creates a folder named as the hash of the heading
* And in that folder it creates a markdown file with the heading and the label as the file name

So what have the init_new actually created?

* Are they all 'chimes'?
* Are they something 'cas' (content adressable storage)?
* I anything they are 'content adressable headings'? (cah?)
* Or what is a good name for something indexed by a heading-to-hash id?

## 20260930

It seems I now have a working emls-to-chimes in [Consider take 2 on eml-to-chime python mechanism?](../session/aa98c723/session.md)?

So it is time to put together the whole pipe todo-mails-to-chimes and git-repo-to-web-site?

* I have the to_site scripts in [Consider a way to filter out all files that is reachable from a site with an index.md root document?](../session/805fef21/session.md)
* And I have the the eml-to-chime in [Consider take 2 on eml-to-chime python mechanism?](../session/aa98c723/session.md)

I created [Consider to vibe code a working emls-to-chimes and to_site integration?](../session/afaa732d/session.md) for this.


## 20260929

Created * [Consider a way to filter out all files that is reachable from a site with an index.md root document?](../session/805fef21/session.md)

It seems there are some tools we need to use jekyll to generate a static site from a git repo in the same way Github Pages does it?

* I want to first create a site source with ONLY the files reachable from a site starting at index.md in the git repo root.
* I want to then transform all images to jpeg to work on the web
  * I have tiff,png, jpeg

IMPORTANT! For Jekyll to treat links correctly ALL links must be RELATIVE!

* It seems Jekyll leaves absolute links untouched...?

I now also vibe coded publish_site.py that copies to a folder 'public_html' for easy intergation and upload to web hotell that uses that folder name for the site root folder.

Now we can place these python scripts on a root folder named say 'to_site' and do ```>python3 ./to_site/to_site .```

Now it is time for take 2 on eml-to-chime?

## 20260915

Time to do some more work on [Consider ways to mirror Jekyll Github Pages generation on local git repos?](../session/b214e74e/session.md).


## 20260914

Time to commit some progress.

* session/71388c86 (mail eml to chime generator)
* session/b214e74e (local jekyll site generator)

Good!

* We have a way to apply Jekyll locally to a Githb Pages configured git-repo ok.
* We have a mechnism to turn 'simple' eml-file to chimes ok.

So we are close to tie these together in 'chime' to get todo-mail eml-file -> chime -> add and commit in 'chime' repo?

## 20260912

I now think it is time to try a batch run on my almost 4500 Todo-mails with the current eml_to_markdown-script?

* I want the script to wine about what it fails to parse in the eml-file (e-mail).
  * That is, I currently fail on mail parts with unsupported content 

## 20260911

I dont like to transform mail eml-file to markdown over html.

maybe I can go for a python script that goes from a mail eml-file directly to markdown?

I continued thinking in [Consider ways to transform a mail eml-file into a chime folder with chime.md and image files?](../session/71388c86/session.md)

## 20260910

So I created this 'plaiground' git repo and project to have a home for my AI interactions and to keep AI sandboxed from any production code.

* I can have the AI get at code here and decide later if and how to integrate it intp production code.
* I can freely experiment (play around with) different harnesses and LLM:s.
* I can version control and document my progress and result with LLM:s, harnesses and AI related tooling for later reference and re-use.

So let's see how this plays out?

I now created [Consider ways to transform a mail eml-file into a chime folder with chime.md and image files?](../session/71388c86/session.md)

May aim was to sandbox claude to a 'session' folder.

Ok, Claude does its thing allright.

* But I feel out-of-touch.
* I need to remember to now refactor all the code it created to my taste and understanding!

At this stage I seem to have two scripts that at leats works on the example emf-file.

* eml_to_httml.py
  * It takes an eml-file as argument
  * It parses the eml-file and extracts all images to png-files
  * It transforms the mail body into a static html page (file)
  * The html-file refers to local png-images.
* html_to_markdown.py
  * It takes a path to an html-folder as argument
  * It creates a folder 'markdown' paralell to the html folder
  * It transfers all 'non html-files' to the markdon folder
  * It then transforms 'in code' the html to markdown as-is

This seems to work in the current state.

* But I have to tests.
* And I have no batch mechanism

So how do I iterate this with my aim to sanbox claude?

* Should I create a new session and seed it with the result from previous session?
* Or can I continue in the same session a bt further?
  * E.g., have claude implement tests for the two scripts?