## Tone mapping, a.k.a HDR imaging.
* librawprocessor provides two different tone mappings:
  1. Drago - Alogrithm of Logarithmic mapping operator in year 2003.
  1. Reinhard - Global and/or local tone mapping operator in year 2005.

## Original programmed :
  - FreeImage3 lib. Design and implementation by Herv?Drolon (drolon@infonie.fr)
  - case of Reinhard, Mihail Naydenov (mnaydenov@users.sourceforge.net)

## Alogrithm of Logarithmic mapping operator 
* Referenced:
  1. F. Drago, K. Myszkowski, T. Annen, and N. Chiba,
    - Adaptive Logarithmic Mapping for Displaying High Contrast Scenes, Eurographics 2003.

## Global and/or local tone mapping operator
* Referenced:
  1. Erik Reinhard and Kate Devlin, 'Dynamic Range Reduction Inspired by Photographer Physiology'
     - IEEE Transactions on Visualization and Computer Graphics, 11(1), Jan/Feb 2005.
  1. [2] Erik Reinhard, 'Parameter estimation for photographic tone reproduction'
     - Journal of Graphics Tools, vol. 7, no. 1, pp. 45?1, 2003.

## Re-programmed for librawprocessor
  - Raphael Kim ( rageworx@gmail.com, rage.kim@gmail.com )

### Example: Adjusting tone mapped image with algorithm of Drago.
* Input parameters
  - p1 = gamma, default 1.0f.
  - p2 = exposure, default 0.0f.
  - p3 = not used.
  - p4 = not used.
```
    RAWProcessor* rawp = new RAWProcessor( "test_1000h.img", 1000 );
    if ( rawp != NULL )
    {
        if ( rawp->isLoaded() == true )
        {
            // Using Drago algorithm with default gamma 1.0f and exposure shitfs 2.5f.
            rawp->AdjustToneMapping( TONEMAP_TYPE_DRAGO, 1.0f, 2.5f, 0.0f, 0.0f );
        }

        delete rawp;
    }
```

### Example: Adjusting tone mapped image with algorithm of Reinhard.
* Input parameters
  - p1 = intensity, ranged in -8.0f to 8.0f. ( default = 0.0f )
  - p2 = contrast, ranged in 0.3f to 1.0f. ( default = 0.0f )
  - p3 = adaptation, ranged in 0.0f to 1.0f. ( default = 1.0f )
  - p4 = color correction, ranged in 0.0f to 1.0f ( or 2.0f, default = 0.0f )
```
    RAWProcessor* rawp = new RAWProcessor( "test_1000h.img", 1000 );
    if ( rawp != NULL )
    {
        if ( rawp->isLoaded() == true )
        {
            // Using Reinhard algorithm with complex parameters.
            rawp->AdjustToneMapping( TONEMAP_TYPE_REINHARD, 
                                     4.0f, 0.4f, 1.0f, 1.8f );
        }

        delete rawp;
    }
```
