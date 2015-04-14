### Install package

at first install the package from CRAN(you can also install it from [github](https://github.com/geoffjentry/twitteR))

    > install.packages("twitteR")


### Authenticate yourself

1. if you like me, you try to run it localy and also don't have any app of you on twitter, you should go to [create new tweeter app](https://apps.twitter.com/app/new)
where you schould also define a *Callback URL* as http://127.0.0.1:1410/

2. then run:
    
    > setup_twitter_oauth("your api key", "your secret key")

    [1] "Using browser based authentication"
    Use a local file to cache OAuth access credentials between R sessions?
    1: Yes
    2: No

choose 1. you may don't have an *httpuv* package, than your auth process will fail, install it and run *setup_twitter_oauth* again. if all goes write you should see a browser dialog with a button to sign in. do it and you should be authenticated. 


### Usage

let us look for existing R tweets

    > r.tweets = searchTwitter('#r', n=100)
    > length(r.tweets)
    > [1] 100

  



 