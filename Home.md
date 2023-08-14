# Welcome

Welcome to your wiki! This is the default page we've installed for your convenience. Go ahead and edit it.

## Extreme Programming (XP)

Extreme programming (XP) is a paradigm based on four principles believed to underlie software development, and then taken respectively to their ‘extremes’. The first principle is the importance of communication between the customer and team, or ‘Listening’. The client specifies how the system should work via descriptions of how the system may operate – user stories, and helps the team formulate functional tests to test the overall end-to-end behaviour of the system with respect to client expectations of how it should behave. 

The second principle is the significance of iterative design and development – in contrast to structured approaches where the entire program is designed with potential future functionality and generality in mind, in XP the program is built to meet immediate needs and should not be cluttered by unnecessary complexity from speculative features, and as requirements shift, iterative design and development is employed. This rapid loop of acquiring new specifications and needs from the client, designing, developing, and testing makes up agile programming more generally.

The third principle is the importance of cooperative and fast-paced coding driven alongside unit testing, and the fourth principle is the importance of driving the development cycle with testing – unit testing on the programmers’ part, functional testing on the tester’s part, and then the rapid integration of corrections and changes. 

To allow effective team cooperation across this cycle, the team should flexibly assume roles – a manager to handle logistics and inter-team communications, a tracker interfacing between the programmers and other team members and taking necessary actions in response, programmers, testers, and a doomsayer to provide necessary critical feedback on team progress.


## Wiki features

This wiki uses the [Markdown](http://daringfireball.net/projects/markdown/) syntax. The [MarkDownDemo tutorial](https://bitbucket.org/tutorials/markdowndemo) shows how various elements are rendered. The [Bitbucket documentation](https://confluence.atlassian.com/x/FA4zDQ) has more information about using a wiki.

The wiki itself is actually a git repository, which means you can clone it, edit it locally/offline, add images or any other file type, and push it back to us. It will be live immediately.

Go ahead and try:

```
$ git clone https://bitbucket.org/comp3988-th16-03-p39/groundwater_quality.git/wiki
```

Wiki pages are normal files, with the .md extension. You can edit them locally, as well as creating new ones.

## Syntax highlighting


You can also highlight snippets of text (we use the excellent [Pygments][] library).

[Pygments]: http://pygments.org/


Here's an example of some Python code:

```python

def wiki_rocks(text):
    formatter = lambda t: "funky"+t
    return formatter(text)
```


You can check out the source of this page to see how that's done, and make sure to bookmark [the vast library of Pygment lexers][lexers], we accept the 'short name' or the 'mimetype' of anything in there.
[lexers]: http://pygments.org/docs/lexers/


Have fun!