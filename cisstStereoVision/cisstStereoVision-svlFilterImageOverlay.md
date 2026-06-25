> [!IMPORTANT]
> **This wiki page is outdated and no longer maintained.**
> The official documentation has moved to Read the Docs: **[https://cisst.readthedocs.io/](https://cisst.readthedocs.io/)**

***

# svlFilterImageOverlay class

## svlFilterImageOverlay:: public methods

| Name | Description |
|------|-------------|
|`int AddInputImage(const std::string & name)` | |
|`int AddInputTargets(const std::string & name)` | |
|`int AddInputBlobs(const std::string & name)` | |
|`int AddInputText(const std::string & name)` | |
|`void AddOverlay(svlOverlay & overlay)` | |
|`int AddQueuedItems()` | |

## Overlay Objects

| Class name | Description |
|------------|-------------|
|`svlOverlayStaticRect`||
|`svlOverlayStaticEllipse`||
|`svlOverlayStaticTriangle`||
|`svlOverlayStaticPoly`||
|`svlOverlayStaticBar`||
|`svlOverlayStaticText`||
|`svlOverlayText`||
|`svlOverlayStaticImage`||
|`svlOverlayImage`||
|`svlOverlayTargets`||
|`svlOverlayBlobs`||
|`svlOverlayFramerate`||
|`svlOverlayTimestamp`||
|`svlOverlayAsyncOutputProperties`||

## Code samples

* [Tutorial part 6](/jhu-cisst/cisst/wiki/cisstStereoVision-tutorial-6)