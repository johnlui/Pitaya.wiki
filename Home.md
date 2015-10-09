## Basic use

You are recommended to [use it manually](https://github.com/johnlui/Pitaya/#manually).

### Import
If you drag Pitaya project into your project, you may need to import it before use it:

```swift
import Pitaya
```

### GET

Just give Google a hit:

```swift
Pitaya.request(.GET, url: "https://www.google.com", errorCallback: nil, callback: nil)
```

### GET with callback

```swift
Pitaya.request(.GET, url: "http://httpbin.org/get", errorCallback: nil) { (data, response) -> Void in
    print("Got it!")
}
```

### GET the String

```swift
Pitaya.request(.GET, url: "http://httpbin.org/get", errorCallback: nil) { (data, response) -> Void in
    let string = NSString(data: data!, encoding: NSUTF8StringEncoding) as! String
    print(string)
}
```

### GET all http headers

```swift
Pitaya.request(.GET, url: "http://httpbin.org/get", errorCallback: nil) { (data, response) -> Void in
    for (i,j) in response!.allHeaderFields {
        print("\(i): \(j)")
    }
}
```


