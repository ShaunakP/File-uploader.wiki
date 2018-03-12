# uxFileUploader

### HTML code:

Add below script tag to your HTML document:
<script src="//static.filestackapi.com/v3/filestack-0.11.1.js"></script>


### Javascript code:

```javascript
$("#upload-button").uxFileUploader({


})
.on("ux.fileUploadSuccess", function(event){
    alert("Logic fields are valid! Please execute your code..");
})
.on("ux.fileUploadFail", function(event){
    alert("Logic fields are valid! Please execute your code..");
});

$("#upload-button").uxFileUploader("showPicker");
ux.fileuploader.upload([files],options, successCallback, failureCallback);
ux.fileuploader.delete([files],options, successCallback, failureCallback);

```
