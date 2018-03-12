# uxFileUploader

### HTML code:

Add below script tag to your HTML document in order to use Filestack FilePicker:
<script src="//static.filestackapi.com/v3/filestack-0.11.1.js"></script>


### Javascript code:

```javascript
//Initialize file uploader to be called on click of button
options = {
   accept: ["image","video","audio","pdf","doc","xls","txt", "any"],
   minFiles: 1,
   maxFiles: 20,
   maxSize: 1024, 
   concurrenctUploads: 4,
   retryTimes: 2
}
$("#upload-button").uxFileUploader(options)
.on("ux.filesUploaded", function(event){
    
})
.on("ux.filesFailed", function(event){
   
});

//To show file picker on click of a button
$("#upload-button").uxFileUploader("showPicker");

//Stand-alone Upload function to upload single or multiple files to bucket
ux.fileUploader.upload([fileUrls], successCallback, failureCallback);
ux.fileUploader.upload([fileUrls], options, successCallback, failureCallback);

//Stand-alone Delete function to delete multiple files from bucket
ux.fileUploader.delete([fileUrls], successCallback, failureCallback);
ux.fileUploader.delete([fileUrls], options, successCallback, failureCallback);

```
