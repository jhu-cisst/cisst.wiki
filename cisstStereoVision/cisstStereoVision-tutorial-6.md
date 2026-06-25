> [!IMPORTANT]
> **This wiki page is outdated and no longer maintained.**
> The official documentation has moved to Read the Docs: **[https://cisst.readthedocs.io/](https://cisst.readthedocs.io/)**

***

# cisstStereoVision Architecture

 * [Handling image overlays](/jhu-cisst/cisst/wiki/cisstStereoVision-svlFilterImageOverlay)

# Example 6 - Image Overlays

## List of files

* `CMakeLists.txt`: CMake script for creating compiler dependent projects
* `CMyEventHandler2.h`: Image window event handler class declaration
* `CMyEventHandler2.cpp`: Image window event handler class definition
* `main.cpp`: Application entry point (`main()` function)
* `xray.avi`: Sample video file
* `wall.bmp`: Sample image file

All files can be found under `cisstStereoVision/examples/tutorial5`.

## Source code

### CMake

```cmake
PROJECT(svlTutorial5)

FIND_PACKAGE(cisst REQUIRED)

IF(cisst_FOUND)

    INCLUDE(${CISST_USE_FILE})

    ADD_EXECUTABLE(${PROJECT_NAME}
                   CMyEventHandler2.h
                   CMyEventHandler2.cpp
                   main.cpp
                   )

    CISST_TARGET_LINK_LIBRARIES(${PROJECT_NAME} cisstCommon cisstVector cisstOSAbstraction cisstMultiTask cisstStereoVision)

    # Copy media files to the build directory
    CONFIGURE_FILE(${CMAKE_SOURCE_DIR}/wall.bmp ${CMAKE_BINARY_DIR}/wall.bmp COPYONLY)
    CONFIGURE_FILE(${CMAKE_SOURCE_DIR}/xray.avi ${CMAKE_BINARY_DIR}/xray.avi COPYONLY)

ENDIF(cisst_FOUND)
```

### Even handler declaration

```c++
#include <cisstStereoVision/svlFilterImageWindow.h>
#include <cisstStereoVision/svlOverlayObjects.h>

class CMyEventHandler2 : public svlWindowEventHandlerBase
{
public:
    CMyEventHandler2();

    void OnUserEvent(unsigned int winid, bool ascii, unsigned int eventid);

    svlOverlayStaticText* TextBox;
    svlOverlayStaticPoly* Path;
    bool LMouseButtonPressed;
};
```

### Event handler implementation

```c++
#include "CMyEventHandler2.h"

CMyEventHandler2::CMyEventHandler2() :
    TextBox(0),
    Path(0),
    LMouseButtonPressed(false)
{
}

void CMyEventHandler2::OnUserEvent(unsigned int winid, bool ascii, unsigned int eventid)
{
    if (!ascii) {
        int x, y;
        GetMousePos(x, y);

        switch (eventid) {
            case winInput_LBUTTONDOWN:
                LMouseButtonPressed = true;
                if (Path) {
                    // Reset path
                    svlOverlayStaticPoly::Type path;
                    Path->SetPoints(path);
                    // Add starting point
                    Path->AddPoint(x, y);
                }
            break;

            case winInput_LBUTTONUP:
                LMouseButtonPressed = false;
            break;

            case winInput_MOUSEMOVE:
                if (LMouseButtonPressed && Path) {
                    Path->AddPoint(x, y);
                }
                if (TextBox) {
                    std::stringstream sstr;
                    sstr << "(" << x << ", " << y << ")";
                    TextBox->SetText(sstr.str());
                }
            break;
        }
    }
}
```

### Main program

```c++
#include <cisstStereoVision.h>
#include "CMyEventHandler2.h"

int main()
{
    svlInitialize();

    ////////////////////
    // Setup overlays //
    ////////////////////

    // Rectangle overlay
    svlOverlayStaticRect rect_overlay(0,                           // video channel
                                      true,                        // visible
                                      svlRect(400, 185, 474, 234), // rectangle size and position
                                      svlRGB(128, 64, 64),         // color
                                      true);                       // filled

    // Ellipse overlay
    svlOverlayStaticEllipse ellipse_overlay(0,                    // video channel
                                            true,                 // visible
                                            svlPoint2D(440, 327), // rectangle size and position
                                            48,                   // radius horizontally
                                            32,                   // radius vertically
                                            60.0,                 // angle
                                            svlRGB(64, 128, 64),  // color
                                            true);                // filled

    // Triangle overlay
    svlOverlayStaticTriangle tri_overlay(0,                   // video channel
                                         true,                // visible
                                         200, 250,            // triangle corners
                                         350, 231,
                                         254, 303,
                                         svlRGB(64, 64, 200), // color
                                         true);               // filled

    // Text overlay
    svlOverlayStaticText text_overlay(0,                         // video channel
                                      true,                      // visible
                                      "",                        // text
                                      svlRect(250, 10, 330, 26), // bounding rectangle
                                      14.0,                      // font size
                                      svlRGB(255, 255, 255),     // text color
                                      svlRGB(32, 32, 32));       // background color

    // Still image overlay
    svlSampleImageRGB img;
    svlImageIO::Read(img, 0, "wall.bmp");
    svlOverlayStaticImage image_overlay(0,                // video channel
                                        true,             // visible
                                        img,              // image sample
                                        vctInt2(20, 260), // position
                                        255);             // alpha (transparency)

    // Live image overlay (picture in picture)
    svlOverlayImage image_overlay_live(0,               // video channel
                                       true,            // visible
                                       "image",         // image input name
                                       0,               // image input channel
                                       vctInt2(15, 15), // position
                                       255);            // alpha (transparency)

    // Path overlay
    svlOverlayStaticPoly::Type path;
    svlOverlayStaticPoly path_overlay(0,                  // video channel
                                      true,               // visible
                                      path,               // initial path
                                      svlRGB(0, 255, 0)); // color

    ///////////////
    // Stream #1 //
    ///////////////

    svlStreamManager stream;
    svlFilterSourceVideoCapture source(1);
    svlFilterImageOverlay overlay;
    svlFilterImageWindow window;

    // Setup video capture source
    source.SetDevice(0);

    // Add items to overlay filter
    overlay.AddOverlay(rect_overlay);
    overlay.AddOverlay(ellipse_overlay);
    overlay.AddOverlay(tri_overlay);
    overlay.AddOverlay(text_overlay);
    overlay.AddOverlay(image_overlay);
    overlay.AddOverlay(image_overlay_live);
    overlay.AddOverlay(path_overlay);
    overlay.AddInputImage("image");
    overlay.AddQueuedItems(); // Don't wait till `Play`; add right now

    // Setup window event handler
    CMyEventHandler2 event_handler;
    event_handler.TextBox = &text_overlay;
    event_handler.Path = &path_overlay;
    window.SetEventHandler(&event_handler);

    // Assemble stream #1
    stream.SetSourceFilter(&source);
    source.GetOutput()->Connect(overlay.GetInput());
    overlay.GetOutput()->Connect(window.GetInput());

    ///////////////
    // Stream #2 //
    ///////////////

    svlStreamManager stream2;
    svlFilterSourceVideoFile source2(1);
    svlFilterImageResizer resizer;

    // Setup video file source
    source2.SetFilePath("xray.avi");

    // Setup image resizer filter
    resizer.SetOutputRatio(0.6, 0.6);

    // Assemble stream #2
    stream2.SetSourceFilter(&source2);
    source2.GetOutput()->Connect(resizer.GetInput());
    resizer.GetOutput()->Connect(overlay.GetInput("image"));

    stream.Play();
    stream2.Play();

    char ch;
    std::cin >> ch;

    stream.Release();
    stream2.Release();

    return 0;
}
```