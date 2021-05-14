Welcome to the notes wiki!

generally this applet will improve in the next few days but for now basic functionality is achieved by adding this script to your $PATH -->

I've got it sitting in my ~/bin folder but you can move it to /usr/bin and it'll execute from there no trouble so long as you've made it executable.

How to use the script:

1. clone this repository or copy the code to a local file directly
2. make it executable with: sudo chmod a+x and move it to wherever you'd like to call it from
(note that if you have it living inside ~/bin/ you'll need to export that target folder to your path with: export PATH=${PATH}:/home/username/bin
3. create the folder: ~/bin/reference (notes will live here by default) or edit the notes script and update the $path variable to point somewhere else like ~/Desktop/my_notes/ **be sure to leave that trailing slash on the end
4. call the applet with 'notes' 
5. run 'notes -h' first so you can read the quick-use help and start writing notes with notes -n <notename>
(can also copy whatever kind of existing .txt files you have into this directory)


notes uses CAT to read the contents of a note to the CLI if you offer it the name of the note you want to read:

$ notes example
"hey cool!"

notes will also create a new note *(uses vim) if you offer it the flag -n and a name for a file (also edits existing notes if you specify the name):

notes -n "new_note"
Vim editor (quit vim with :wq or :q! to not save) --> you can adjust the editor by modifying the notes script line $editor to point at 'nano' or other cli editor of choice 'emacs' whatever.

you can also do two types of query with notes:

notes -f ==> searches the names of your notes so you can then open them via direct name, searches on string best fit, so if you apply leading characters it'll provide all matches:

notes -f exam = 
example exam_notes exam_data example3

you can also use grep with notes with the -g flag. To be added is specifying which note the grep comes from, but the point really is more about 'I'm seeking this string tell me where I might have written it down'

notes -g "hey" 
>> "hey cool!"


if you get lost notes -h or notes --help will display this text and a few examples.

Feel free to drop a pull request if you have a way to improve with more features or wanted to suggest some new handler routines besides find and grep. I would also encourage you to submit issues if you find them. Mostly I built this so I can have a quick note system similar to TLDR but with more of a focus on "remembering syntax for nmcli commands in the field" or "what is the layout of an ipv6 address and some examples" --> less explicitly for COMMANDS but more APPLIED USAGE. Also nice to have a quick space to dump thoughts and query them later.