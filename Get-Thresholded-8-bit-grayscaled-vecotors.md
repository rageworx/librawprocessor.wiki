## Example
* Getting 8 bit grayscaled unsigned char vector from RAWProcessor.
* You should make this vector to local system image as like windows BMP.
```
    WeightAnalysisReport wreport;
    vector<unsigned char> downscaled;

    wreport.timestamp = GetTickCount(); /// it doesn't need but doing for debug.
    wreport.threshold_wide_min = 0;
    wreport.threshold_wide_max = 1204;  /// set range for 0 to 1024 of maximum 65535

    rawproc->Get8bitThresholdedImage( wreport, &downscaled, false );
```