Let's begin with a simple helper definition. We'll define a new "math.square" helper method, that returns the square of any given number:

```
author = "sorcerykid"
version = "1.0"
license = "MIT"
depends = { }
imports = { }

return function (v)
	return v ^ 2
end
```

After some basic unit-testing, I then login to the Management Console at `plugins.mytuner.net:30005` with my ContentDB username and submit the helper for review into the Bitbucket VCS. Assuming the helper is approved, it will be converted to a helper definition and published to the the Remote Repository.

![image](https://user-images.githubusercontent.com/24327224/154592814-fbfab783-2ecb-4763-b77f-af43d22ed9b9.png)

Now, on my local machine, I can easily incorporate this helper function into my mod as follows:

```
plugins.require("math.square")
print(math.square(2))
```

That's literally all there is to it! The helper will be downloaded via HTTPS from the remote repository at `plugins.mytuner.net` and installed within my local repository at server startup. If there were any dependencies, all of those would be downloaded and installed as well.

On subsequent server startups, of course, the helper will be loaded directly from my local repository, so there is no requirement to even be connected to the Internet. The entire process is very efficient, almost imperceptible from an end-user perspective.