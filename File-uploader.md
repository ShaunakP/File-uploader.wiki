# uxFileUploader

### HTML code:

Add below script tag to your HTML document in order to use Filestack FilePicker:
<script src="//static.filestackapi.com/v3/filestack-0.11.1.js"></script>


### Javascript code:

```javascript
//Initialize file uploader to be called on click of button
options = {
   accept:["image","video","audio","pdf","doc","xls","txt", "any"], //default-any
minFiles:1,
      maxFiles:10,
      maxSize:10485760 (1024*1024*10)
      imageMax: [800, 600],
      imageMin: [800, 600],
      disableThumbnails: true
uploadInBackground: false
disableTransformer: true
rejectOnCancel: true
allowManualRetry: false
rootId ='__filestack-picker'
concurrency: 4,
transformations: { rotate: true },
transformations: { crop: true },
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
