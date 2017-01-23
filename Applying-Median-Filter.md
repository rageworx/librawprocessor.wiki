### Example: Applying Median Filter.
```
    RAWProcessor* rawp = new RAWProcessor( "test_1000h.img", 1000 );
    if ( rawp != NULL )
    {
        if ( rawp->isLoaded() == true )
        {
            rawp->ApplyMedianFilter();
        }

        delete rawp;
    }
```
* Median filter may damage your normal image as like a filter of 'Posterize'.
* Recommend to use after strong sharpness as increase raised noise signals.