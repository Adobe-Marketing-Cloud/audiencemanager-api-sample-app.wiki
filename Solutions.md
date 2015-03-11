# Solutions:
## Exercise 1
Make a request to `POST https://api.demdex.com/oauth/token`. The request header should include 
`Authorization: Basic BASE_64_ENCODED(<clientId>:<clientSecret>)`
   
The content type you are sending is "application/x-www-form-urlencoded" so you should include the header `Content-Type: application/x-www-form-urlencoded`. The token response is json so content you'll accept is "application/json", so you may include the header `Accept: application/json`. The request body you are sending is `grant_type=password&username=<username>&password=<password>`.

Use exercise-1-get-token.sh (in master branch)

## Exercise 2
To create the data source you'll `POST https://api.demdex.com/v1/datasources/`
with these headers: `Authorization: Bearer <access_token>`, `Accept: application/json`, and `Content-Type: application/json`. The request body is: 

```
{
    "name":"blog",
    "uniqueTraitIntegrationCodes":false,
    "uniqueSegmentIntegrationCodes":false
}
```


To create the trait folder you'll `POST https://api.demdex.com/v1/folders/traits/`
with these headers: `Authorization: Bearer <access_token>`, `Accept: application/json`, and `Content-Type: application/json`. The request body is: 

```
{
    "name":"Blog Post Reader",
    "parentFolderId":0
}
```

Use exercise-2-datasource-folders.sh (in master branch)

## Exercise 3
To create a trait you need to do a `POST https://api.demdex.com/v1/traits/` with the following JSON:
```
{
    "name" : "Read <Blog Postname>",
    "integrationCode" : "blogPostId-<id>",
    "dataSourceId" : <id of datasource created in exercise 2>,
    "folderId" : <id of the blog post reader folder created in exercise 2>,
    "traitType" : "RULE_BASED_TRAIT", 
    "traitRule" : "blogPostId==<id>"
}
```

You need to modify `Application.newPost()` to make these requests. You can use `Application.audienceManagerWS(String the_part_of_the_url_after_/v1/)`. This helper method sets the content type, accept type, and authorization headers (based on the access token) for the request. 

See https://github.com/Adobe-Marketing-Cloud/audiencemanager-api-sample-app/commit/9caa5ef09152351efba616d50c56d885caba2ea7

## Exercise 4
This is a similar request to Exercise 3, but with a different rule. You modify `Application.getTags()`. 
```
{
    "name" : "Tag <tag-label>",
    "integrationCode" : "tag-<tag-label",
    "dataSourceId" : <id of datasource created in exercise 2>,
    "folderId" : <id of the blog post tag folder created in exercise 2>,
    "traitType" : "RULE_BASED_TRAIT", 
    "traitRule" : "tag==<tag-label>"
}
```
See https://github.com/Adobe-Marketing-Cloud/audiencemanager-api-sample-app/commit/f4eb5e8a3abb189510b388a37ee37bbda24660aa

## Exercise 5
For this exercise you will need to do a `POST https://api.demdex.com/v1/signals/derived/`
```
{
    "sourceKey", "blogPostId",
    "sourceValue", <blogPostId>,
    "targetKey", "author",
    "targetValue", <author email>
}
```
This requests needs to be in `Application.newPost()`. 

See https://github.com/Adobe-Marketing-Cloud/audiencemanager-api-sample-app/commit/9dc3d5f543f690b4601ba69b16e12bd96da8be83

## Exercise 6
For this exercise you'll modify `Application.newPost()` again to create segments. There are three different requests you'll make. The POST requests will have the headers: `Authorization: Bearer <access_token>`, `Accept: application/json`, and `Content-Type: application/json`. You do not need need to specify Content-Type for GET. 

First to see if the segment exists `GET https://api.demdex.com/v1/segments/ic:industry-<industryId>`. If the status code that comes back is `404`, the segment doesn't exist and you should create it. 

To create the segment, you'll make a `POST https://api.demdex.com/v1/segments/` with the request body:
```
{
    "integrationCode" : "industry-<industryId>",
    "folderId" : 0,
    "name" : "Industry <industry label>",
    "dataSourceId" : <dataSource from exercise 2>",
    "segmentRule" : "<created trait id>T"
}
```

If the segment does exist, you'll update the segment with a `PUT https://api.demdex.com/v1/segments/ic:industry-<industryId>`:

```
{
    "integrationCode" : "industry-<industryId>",
    "folderId" : 0,
    "name" : "Industry <industry label>",
    "dataSourceId" : <dataSource from exercise 2>",
    "segmentRule" : "<previous segment rule> OR <created trait id>T"
}
```

See https://github.com/Adobe-Marketing-Cloud/audiencemanager-api-sample-app/commit/0553e770f3cf2fb39f85fc3b771cf09c65e4ff52

## Exercise 7
See https://github.com/Adobe-Marketing-Cloud/audiencemanager-api-sample-app/commit/dedde4eb495aedead2b271480d92213eea0a070b

## Exercise 8
See https://github.com/Adobe-Marketing-Cloud/audiencemanager-api-sample-app/commit/bcac3dab98c35ee042d8d0d8c70df68748dbd5fc