Web API have been created to allow other application to get the data. It is used for example in my [Flutter application](https://github.com/AlexScotte/CVFlutter/wiki). 

For example the request "https://ascottecv.azurewebsites.net/profile" will return something like that:

<details>
<summary>  Example of response </summary>

<p>

```yaml

{
  "profile" : {
    "age" : 18,
    "backgroundImageUrl" : "",
    "birthDate" : "01/01/1991",
    "description" : "Profile description\\n\\n\\n",
    "firstName" : "John",
    "hobbies" : [ {
      "id" : 0,
      "name" : "Hobby 1"
    }, {
      "id" : 1,
      "name" : "Hobby 2"
    }, {
      "id" : 2,
      "name" : "Hobby 3"
    } ],
    "imageUrl" : "",
    "job" : "Job",
    "lastName" : "Doe",
    "location" : "Location"
  }
}

```

</p>
</details>  