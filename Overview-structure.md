Welcome to the Lazada500px wiki!
This page guide through the architecture of the project.

# Quick look
Overall, the project follows MVVM pattern with some modifications. 
Business part is implemented by services. 
All services are managed by `LTCoreService`. 
All view controllers should keep a reference to the core service in order to work with business part.

Question please send to [anhtuanpk2000@gmail.com](mailto://anhtuanpk2000@gmail.com) 

# Services
Currently, for demo purpose, the project has few basic services
* 500px api service: interact with 500 px REST API. Each implemented API should create a pair Request/Response object. Response is parsed into model object(listed in Model group).
* File service: working with download file from internet. Cache management hasn't implemented yet.
* DB service: will be manage to save user's data. Hasn't implemented yet.

# Core service - Singleton or not
Despite Singleton is very convenience in usage, but it also causes lot of difficulties in testing. So avoid to use it. `LTCoreService` is allocated once in `AppDelegate` and need to be passed to whoever want to use it. However, you can also call `[LTCoreService service]` to access this object. It mimics singleton behavior but still provide ability to create mock object for testing.

# View model - model
As mentioned before, `500pxAPIService` will returns value defined as model. But in interaction with view controller, we will wrap model in its view model class. Some pair can be found are `LTPhoto` and `LTCategoryPhotosViewModel` (sorry the name could be confuse) or `LTCategory` and `LTCategoryViewModel`.

# What is `Render` class
You can notice `DetailPhotoViewController` doesn't handle any collection view delegate. Instead, it is handled by a render class. It will requires an extra `delegate` to callback user actions. But this kind of implementation will have ability to reuse the `Render` class, where some part of other controller may display the same thing.