# uxFileUploader

### HTML code:

Add below script tag to your HTML document in order to use Filestack FilePicker:
<script src="//static.filestackapi.com/v3/filestack-0.11.1.js"></script>


### Javascript code:

```javascript
//Initialize file uploader to be called on click of button
options = {
   accept:["image","video","audio","pdf","doc","xls","txt", "any"],
   maxFiles:10, //default-10
   imageMax: [1920, 1080],
   imageMin: [320, 240], 
   concurrency : 4,
   storeTo: { path: ""/myfiles/1234.png"" }
   storeTo: { container: 'peddle-finance-dev' }
   storeTo: { access: 'public' }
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
