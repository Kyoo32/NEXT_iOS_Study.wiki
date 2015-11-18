#### Application Transport Security has blocked a cleartext HTTP (http://) resource load since it is insecure. Temporary exceptions can be configured via your app's Info.plist file.
- when I tried to load the json file from url, app threw the above error

#### At first, the code is like below.
> NSURL *blogURL = [NSURL URLWithString: @"http://api.taegon.kim/posts/page/1"]; <br />
> NSData *jsonData = [NSData dataWithContentsOfURL:blogURL]; <br />
> NSLog(@"%@", jsonData);

- you can refer to those libraries.
    - [NSJSONSerialization](https://developer.apple.com/library/ios/documentation/Foundation/Reference/NSJSONSerialization_Class/index.html#//apple_ref/doc/uid/TP40010946-CH1-SW10)
    - [NSData](https://developer.apple.com/library/ios/documentation/Cocoa/Reference/Foundation/Classes/NSData_Class/index.html)


#### I searched the solution.
- [forum in Apple developer](https://forums.developer.apple.com/thread/3544)
- [stackoverflow](http://stackoverflow.com/questions/31254725/transport-security-has-blocked-a-cleartext-http)

- There is one more consideration you can find in reference : [updated iOS version.9](http://ste.vn/2015/06/10/configuring-app-transport-security-ios-9-osx-10-11/)

## why this issue raises?

Apple recommend NSURLSession than NSURLConnection.
NSURLSession is implemented in OS layer. And HTTP/2 plays on NSURLSession.