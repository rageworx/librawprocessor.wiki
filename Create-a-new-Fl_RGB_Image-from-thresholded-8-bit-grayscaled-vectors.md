# Example 
* Make a new Fl_RGB_Image (FLTK RGB Image) from Get8bitThresholdedImage().
```
    WeightAnalysisReport wreport;
    vector<unsigned char> downscaled;

    wreport.timestamp = GetTickCount(); /// it doesn't need but doing for debug.
    wreport.threshold_wide_min = 0;
    wreport.threshold_wide_max = 1204;

    if ( rawproc->Get8bitThresholdedImage( wreport, &downscaled, false ) == true )
    {
	unsigned char* downscaled_raw_buffer = NULL;
	Fl_RGB_Image* newImg = NULL;
	int imgSize = downscaled.size();

	if ( imgSize > 0 )
	{
		downscaled_raw_buffer = new unsigned char[ imgSize * 3 ];

		if ( downscaled_raw_buffer != NULL )
		{
			for( int cnt=0; cnt<imgSize; cnt++ )
			{
				unsigned char* refPixel = &downscaled_raw_buffer[cnt * 3];

				refPixel[0] = downscaled[cnt];
				refPixel[1] = downscaled[cnt];
				refPixel[2] = downscaled[cnt];
			}

			newImg = new Fl_RGB_Image( downscaled_raw_buffer,
                                       rawproc->getWidth(),
                                       rawproc->getHeight(),
                                       3 );
			downscaled.clear();
		}
	}
    }
```