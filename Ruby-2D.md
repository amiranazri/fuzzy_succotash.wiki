Ruby 2D is an entirely open-source project, dependencies included. 

`Installation: gem install ruby2d`

In order to ensure that the visual, audio, and input functionality are all working according to expected standards, a combination of automated tests are used. 

First, you must build the gem as shown above, then you must run all automated tests using the rake command. 

For example, if you wanted to run `game/test.rb` using the standard Ruby interpreter, MRI (CRuby), it would look like this:

`rake game:int test`
