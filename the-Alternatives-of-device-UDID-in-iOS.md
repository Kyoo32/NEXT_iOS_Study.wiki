### ways reference

* [technet](http://technet.weblineindia.com/mobile/what-are-the-alternatives-of-device-udid-in-ios/)
* [tistory](http://10apps.tistory.com/146)


### bug 

* code
```objectc
-(void) getAdvertisingIdentifier {
    NSLog(@"log1 " );
    Class ASIdentifierManagerClass = NSClassFromString(@"ASIdentifierManager");
    NSLog(@"log 1.25 : %@", ASIdentifierManagerClass);
    id identity = [[ASIdentifierManagerClass alloc] init];
    NSLog(@"log 1.5 : %@",identity);
    if (ASIdentifierManagerClass) {
        NSLog(@"log2 " );
        id identifierManager = [ASIdentifierManagerClass sharedManager];
        if ([ASIdentifierManagerClass instancesRespondToSelector:@selector(advertisingIdentifier)]) {
            NSLog(@"log3 " );
            id adID = [identifierManager performSelector:@selector(advertisingIdentifier)];
            self.sUDID = [adID performSelector:@selector(UUIDString)]; // you can use this sUDID as an alternative to UDID
            NSLog(@"log4 %@ ", self.sUDID );
            
        }
    }
}
```

* console

> 2015-12-10 23:42:35.011 NearHoneyTip[4145:297801] log1 <br/>
2015-12-10 23:42:35.011 NearHoneyTip[4145:297801] log 1.25 : (null) <br/>
2015-12-10 23:42:35.011 NearHoneyTip[4145:297801] log 1.5 : (null) <br/>
2015-12-10 23:42:35.012 NearHoneyTip[4145:297801] uuid : (null) <br/>

 NSClassFromString 의도대로 작동안함
