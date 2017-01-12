### Example: Applying Sharpen Filter.
```
    RAWProcessor* rawp = new RAWProcessor( "test_1000h.img", 1000 );
    if ( rawp != NULL )
    {
        if ( rawp->isLoaded() == true )
        {
            RAWProcessor::FilterConfig* filterSharpen = rawp ->GetPresetFilter( PRESET_FILTER_SHARPEN );

            if ( filterSharpen != NULL )
            {
                rawp ->ApplyFilter( filterSharpen );
                rawp ->DiscardFilter( filterSharpen );
            }
        }

        delete rawp;
    }
```

### Example: Applying Blur Filter.
```
    RAWProcessor* rawp = new RAWProcessor( "test_1000h.img", 1000 );
    if ( rawp != NULL )
    {
        if ( rawp->isLoaded() == true )
        {
            RAWProcessor::FilterConfig* filterSharpen = rawp ->GetPresetFilter( PRESET_FILTER_BLUR );

            if ( filterSharpen != NULL )
            {
                rawp ->ApplyFilter( filterSharpen );
                rawp ->DiscardFilter( filterSharpen );
            }
        }

        delete rawp;
    }
```
### Example: Applying User Filter.
```
    RAWProcessor* rawp = new RAWProcessor( "test_1000h.img", 1000 );
    if ( rawp != NULL )
    {
        if ( rawp->isLoaded() == true )
        {
            float matrix_user[] = { -1.0, -1.0, -1.0, -1.0,  8.0, -1.0, -1.0, -1.0, -1.0 };
            RAWProcessor::FilterConfig filterUser;

            filterUser.width = 3;
            filterUser.height = 3;
            filterUser.factor = 1.0f;
            filterUser.bias = 0.0f;
            filterUser.matrix.resize( 9 );
            for( int cnt=0; cnt<filterUser.matrix.size(); cnt++ )
            {
                filterUser.matrix[cnt] = matrix_user[cnt];
            }

            rawp ->ApplyFilter( filterUser);
        }

        delete rawp;
    }
```
