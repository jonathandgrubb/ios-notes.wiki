Welcome to the ios-notes wiki!

### guard (keyword):
use it like a reverse assert. appears to be like unwrapping, but it's for validating the presence of required stuff

### REST:

    let methodArguments : [String : AnyObject] = [
        "method": "flickr.photos.search",
        "api_key": API_KEY,
        "extras": EXTRAS,
        "format": DATA_FORMAT,
        "nojsoncallback": NO_JSON_CALLBACK,
        "text": phraseSearchText.text!
    ]
        
    /* 3 - Initialize session and url */
    let session = NSURLSession.sharedSession()
    let urlString = BASE_URL + escapedParameters(methodArguments)
    let url = NSURL(string: urlString)!
    let request = NSURLRequest(URL: url)
    
    /* 4 - Initialize task for getting data */
    let task = session.dataTaskWithRequest(request) { (data, response, error) in
        
        /* 5 - Check for a successful response */
        /* GUARD: Was there an error? */
    
    }

    /* 9 - start the request */
    task.resume()


### JSON parsing:

        /* 6 - Parse the data (i.e. convert the data to JSON and look for values!) */
        let parsedResult: AnyObject!
        do {
            parsedResult = try NSJSONSerialization.JSONObjectWithData(data, options: .AllowFragments)
        } catch {
            parsedResult = nil
            print("Could not parse the data as JSON: '\(data)'")
            return
        }
            
        /* GUARD: Did Flickr return an error (stat != ok)? */
        guard let stat = parsedResult["stat"] as? String where stat == "ok" else {
            print("Flickr API returned an error. See error code and message in \(parsedResult)")
            return
        }
            
        /* GUARD: Are the "photos" and "photo" keys in our result? */
        guard let photosDictionary = parsedResult["photos"] as? NSDictionary,
            photoArray = photosDictionary["photo"] as? [[String: AnyObject]] else {
                print("Cannot find keys 'photos' and 'photo' in \(parsedResult)")
                return
        }
            
        var totalImages: Int = 0
        for photo in photoArray {
            if photo["url_m"] != nil {
                totalImages++
            }
        }

### JSON types to Swift Types:

	null ==> nil
	Number ==> Int, Float, Double, ...
	String ==> String
	Boolean ==> Bool
	Array ==> [AnyObject]
	Object ==> [String:AnyObject]
	Array of objects ==> [[String:AnyObject]]

### Basic GET:

    overide func viewDidLoad() {
        super.viewDidLoad()

        let imageURL = NSURL(string: "https://www.mydogtrainingonline.com/images/how-to-train-your-dog.jpg")

        let task = NSURLSession.sharedSession().dataTaskWithUrl(imageURL) { (data, response, error) in

            if error == nil {
                let downloadedImage = UIImage(data: data!)

                performUpdatesOnMain {
                    self.imageView.image = downloadedImage
                }
            }

        }

        task.resume()
    }

* note - security will not allow you to use this method with HTTP unless you change something in info.plist.info

        (Generic ALLOW HTTP FOR EVERYTHING)
        > App Transport Security Settings
            > Allow Arbitrary Loads = YES
              (this can also be set per domain somehow)

        (More specific per domain/subdomain)
        > App Transport Security Settings
            > Exception Domains
                > themoviedb.org
                    > NSExceptionAllowsInsecureHTTPLoads = YES
                    > NSIncludesSubdomains = YES        

### Apple's way to build urls: 
NSURLComponents, NSURLQueryItem
(ensures that it only contains safe ASCII characters)

    let components = NSURLComponents
    components.scheme = "https"
    components.host = "api.flickr.com"
    components.path = "/services/rest"
    components.queryItems = [NSURLQueryItem]()

    let queryItem1 = NSURLqueryItem(name: "method", value: "flickr.photos.search")
    let queryItem2 = NSURLqueryItem(name: "api_kehy", value: "1234")
    let queryItem3 = NSURLqueryItem(name: "text", value: "purple")
    
    components.queryItems!.append(queryItem1)
    components.queryItems!.append(queryItem2)
    components.queryItems!.append(queryItem3)

    print(components.URL!)

How they did it in the class:
    
    private func flickrURLFromParameters(parameters: [String:AnyObject]) -> NSURL {
        
        let components = NSURLComponents()
        components.scheme = Constants.Flickr.APIScheme
        components.host = Constants.Flickr.APIHost
        components.path = Constants.Flickr.APIPath
        components.queryItems = [NSURLQueryItem]()
        
        for (key, value) in parameters {
            let queryItem = NSURLQueryItem(name: key, value: "\(value)")
            components.queryItems!.append(queryItem)
        }
        
        return components.URL!
    }


### Chaining network requests:

    func request1() {
        /* initialize session and url */
        let session = NSURLSession.sharedSession()
        let urlString = BASE_URL + escapedParameters(methodArguments)
        let url = NSURL(string: urlString)!
        let request = NSURLRequest(URL: url)
        
        /* Initialize task for getting data */
        let task = session.dataTaskWithRequest(request) { (data, response, error) in
            
            // parse response 1
            response1data = ...

            // call request 2 (with some output of response 1)
            request2(response1data)
        }

        // start the request
        task.resume()
    }

    func request2(requestData) {
        /* initialize session and url */
        let session = NSURLSession.sharedSession()
        let urlString = BASE_URL + escapedParameters(methodArguments)
        let url = NSURL(string: urlString)!
        let request = NSURLRequest(URL: url)
        
        /* Initialize task for getting data */
        let task = session.dataTaskWithRequest(request) { (data, response, error) in
            
            // parse response 2
            response2data = ...

            // reenaable the UI
            performUIUpdatesOnMain {
                self.setUIEnabled(true)
            }
        }

        // start the request
        task.resume()
    }

    func performUIUpdatesOnMain(updates: () -> Void) {
        dispatch_async(dispatch_get_main_queue()) {
            updates()
        }
    }

### Authentication:
Authentication — ensuring someone’s identity (i.e. “we’ve confirmed this user is indeed Jarrod Parkes”)
Authorization — providing someone access to something (i.e. “this user is allowed to post ratings for movies”)
User Data vs. Anonymous Data
Login with API vs. Login on web site


### Completion Handlers:
Completion handlers are closures for a calling method to do stuff with the results of a method it has called... they are used ALL THE TIME

    func usefulMethod(arg1: String, completionHandlerForUsefulMethod: (result: String, error: String?) -> Void) -> Bool {
        // do some stuff
        if arg1 == "do something useful" {
            completionHandlerForUsefulMethod("success!!!", nil)
        } else {
            completionHandlerForUsefulMethod(nil, "Big problems!!!")
        }
    }

    func callingMethod {
        usefulMethod("do something useful") { (result, error) in
            if let error = error {
                print "Awww man!!!"
            } else {
                print result
            }

        }
    }

