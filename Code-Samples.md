Please note, this page is currently under construction...

-----

*All constants used in the following code samples are for demonstration purposes only, feel free to change them as necessary.*


## Generate white noise

```C#
using WavDotNet.Tools.Generators;
...

// Lets create 10 seconds of white noise.
var duration = TimeSpan.FromSeconds(10);

// The amplitude can be thought of as our noise's "volume" (from 0.0 to 1.0);
// where 1 would be maximum volume, and 0 would be silent.
var amplitude = 1.0F;

// The number of samples per second our noise will be rated at.
// (44.1K Hz is standard quality of a CD and most other audio.)
var sampleRate = 44100;

// Instantiate the object that will actually generate our noise. 
var generator = new WhiteNoise(sampleRate);

// Create the noise given the specified arguments
// (as 32-bit floating-point samples).
var samples = generator.Generate32Bit(duration, amplitude);
```

## Create a new wave file

```C#
using WavDotNet.Core;
...

// Get the samples we want to write to the file (should be of type Samples<>).
var samples = GetMyAwesomeSamples();

// The path to wherever we want our file (it is strongly recommended
// to use System.IO.Path.Combine() to concatenate parts of a file path). 
var path = @"C:\test.wav";

// Specify the sample rate (samples per second) of the samples.
uint sampleRate = 44100;

// Now We must create a new Channel object (which will later then be
// added to our WavFileWrite<>.AudioData's property) represent our 
// samples along with a given channel position.
var channel = new Channel<float>(samples, ChannelPositions.Mono);

// The generic parameter should reflect the samples' container type
// (i.e., if the samples are "short"s then specify "short", if the samples
// are "float"s then specify "float").
using (var file = new WavFileWrite<float>(path, sampleRate))
{
    // .AudioData is a mutable collection which you must
    // modify (add channels to) in order to specify what data should be
    // actually written to the file.
    file.AudioData.Add(channel);

    // Calling .Flush() will cause all channels within .AudioData to
    // be interlaced and then physically written to the file (the performance
    // of this will depend on .WritePriority).
    file.Flush();
}
```