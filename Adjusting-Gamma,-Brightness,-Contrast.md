## Adjusting Brightness
* Brightness default value is 0.0f, and ranged in -100.0f to 100.0f.
* If input less 0.0f, you may get darker image if pixel level starts from 0 as darkest.
* If pixel level reversed for dark level starts in highest level, bright input may also reversed.

### Example: Adjusting RAW iamge Brightness
```
    // Input test_1000h.img has reversed pixel level, dark starts in highest.
    // So every input values may also reversed.
    RAWProcessor* rawp = new RAWProcessor( "test_1000h.img", 1000 );
    if ( rawp != NULL )
    {
        if ( rawp->isLoaded() == true )
        {
            rawp->AdjustBrightness( -50.0f ); /// Increase 50% brightness because this image has reversed pixels.
        }

        delete rawp;
    }
```

## Adjusting Gamma
* Gamma default value is 1.0f.
* If input less 1.0f, means darker image if pixel level starts from 0 as darkest.
* If pixel level reversed for dark level starts in highest level, gamma input may also reversed.

### Example: Adjusting RAW iamge Gamma
```
    // Input test_1000h.img has reversed pixel level, dark starts in highest.
    // So every input values may also reversed.
    RAWProcessor* rawp = new RAWProcessor( "test_1000h.img", 1000 );
    if ( rawp != NULL )
    {
        if ( rawp->isLoaded() == true )
        {
            rawp->AdjustGamma( -0.5f ); /// Increase 50% gamma factor because this image has reversed pixels.
        }

        delete rawp;
    }
```

## Adjusting Contrast
* Gamma default value is 0.0f, and ranged in -100.0f to 100.0f.
* If input less 0.0f, means darker image if pixel level starts from 0 as darkest.
* If pixel level reversed for dark level starts in highest level, contrast input may also reversed.
### Example: Adjusting RAW iamge Brightness
```
    // Input test_1000h.img has reversed pixel level, dark starts in highest.
    // So every input values may also reversed.
    RAWProcessor* rawp = new RAWProcessor( "test_1000h.img", 1000 );
    if ( rawp != NULL )
    {
        if ( rawp->isLoaded() == true )
        {
            rawp->AdjustContrast( 50.0f ); /// Decrease 50% contrast factor because this image has reversed pixels.
        }

        delete rawp;
    }
```