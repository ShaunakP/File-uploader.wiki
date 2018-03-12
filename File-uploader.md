# uxFileUploader

### HTML code:

Add below script tag to your HTML document:
<script src="//static.filestackapi.com/v3/filestack-0.11.1.js"></script>


### Javascript code:

```javascript
//Initialize file uploader to be called on click of button
options = {}
$("#upload-button").uxFileUploader(options)
.on("ux.fileUploadSuccess", function(event){
    
})
.on("ux.fileUploadFail", function(event){
   
});

//To show file picker on click of a button
$("#upload-button").uxFileUploader("showPicker");

//Stand-alone Upload function to upload single or multiple files to bucket
ux.fileuploader.upload([fileUrls], successCallback, failureCallback);
ux.fileuploader.upload([fileUrls], options, successCallback, failureCallback);

//Stand-alone Delete function to delete multiple files from bucket
ux.fileuploader.delete([fileUrls], successCallback, failureCallback);
ux.fileuploader.delete([fileUrls], options, successCallback, failureCallback);

```
