# uxFileUploader

### HTML code:

Add below script tag to your HTML document in order to use Filestack FilePicker:
```html
<script src="//static.filestackapi.com/v3/filestack-0.11.1.js"></script>
```

### Javascript code:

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
.on("ux.success", function(event){
    
})
.on("ux.failure", function(event){
   
});

//Stand-alone Upload function to upload single file to bucket
ux.fileUploader.upload(localFileUrl, options)
.on("ux.success", function(response){
    
})
.on("ux.failure", function(error){
   
});

//Stand-alone Delete function to delete single file from bucket
ux.fileUploader.delete(fileUrl)
.on("ux.success", function(response){
  console.log("Status code: " + response.statusCode + " Message: " + response.text);
})
.on("ux.failure", function(response){
  console.log("Status code: " + response.statusCode + " Message: " + response.text);
});

```
