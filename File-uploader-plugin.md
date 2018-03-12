# uxFileUploader

### HTML code:

Add below script tag to your HTML document in order to use Filestack FilePicker:
```html
<script src="//static.filestackapi.com/v3/filestack-0.11.1.js"></script>
```

### File picker code:

```javascript

//Initialize file uploader to be called on click of button
options = {
   accept: ["image","video","pdf","doc","xls","txt", "any"],
   minFiles: 1,
   maxFiles: 20,
   maxSize: 1024, 
   concurrenctUploads: 4,
   retryTimes: 2
}
ux.fileUploader.showPicker(options)
.on("ux.success", function(response){
  //Response is array of uploaded files: See below sample 
})
.on("ux.failure", function(response){
 //Response is array of failed files: See below sample 
});
```

### Success response sample
```
[{
      "filename": "2013-chevrolet-camaro-zl1-convertible-front-view.jpg",
      "handle": "LRo5iqvXSFWx0nk2rAMU",
      "mimetype": "image/jpeg",
      "originalPath": "2013-chevrolet-camaro-zl1-convertible-front-view.jpg",
      "size": 1166998,
      "source": "local_file_system",
      "url": "https://cdn.filestackcontent.com/LRo5iqvXSFWx0nk2rAMU",
      "uploadId": "17a863eae43ed50d353214d478a8818c",
      "originalFile": {
        "name": "2013-chevrolet-camaro-zl1-convertible-front-view.jpg",
        "type": "image/jpeg",
        "size": 1166998
      },
      "status": "Stored",
      "key": "2013-chevrolet-camaro-zl1-convertible-front-view.jpg",
      "container": "peddle-filestack-dev"
}]
```

### Failure response sample
```
[{
      "filename": "FInH1oY.jpg",
      "mimetype": "image/jpeg",
      "originalPath": "FInH1oY.jpg",
      "size": 4481233,
      "source": "local_file_system",
      "uploadId": "fc9e8ec7a46634b680dd9057191437cf",
      "originalFile": {
        "name": "FInH1oY.jpg",
        "type": "image/jpeg",
        "size": 4481233
      }
}]
```

### Upload file code:
```javascript

//Stand-alone Upload function to upload single file to bucket
ux.fileUploader.upload(localFileUrl, options)
.on("ux.success", function(response){
    
})
.on("ux.failure", function(error){
   
});
```

### Delete file code:
```javascript
//Stand-alone Delete function to delete single file from bucket
ux.fileUploader.delete(fileUrl)
.on("ux.success", function(response){
  console.log("Status code: " + response.statusCode + " Message: " + response.text);
})
.on("ux.failure", function(response){
  console.log("Status code: " + response.statusCode + " Message: " + response.text);
});

```
