# Want to create spotify but faster?
```rust
use std::{env, error::Error, fs, path::Path};

use rodio::{self, Source, SourceChain};

fn main() -> Result<(), Box<dyn Error>> {
    // Parse the command line arguments.
    let args: Vec<String> = env::args().collect();
    if args.len() < 2 {
        return Err("Usage: music-player <music-file>".into());
    }
    let music_file = &args[1];

    // Open the music file.
    let file = fs::File::open(Path::new(music_file))?;
    let source = rodio::Decoder::new(file)?;

    // Create a source chain that can be paused and resumed.
    let mut source_chain = SourceChain::new();
    source_chain.append(source);

    // Create a sink that plays the source chain.
    let sink = rodio::Sink::new(&rodio::default_output_device()?);
    sink.set_volume(0.5); // Set the volume to 50%.
    sink.append(source_chain);

    // Control the music playback with the following functions:
    sink.pause(); // Pause the music.
    sink.play(); // Play the music.
    sink.next(); // Play the next track in the source chain.
    sink.previous(); // Play the previous track in the source chain.

    Ok(())
}
```
This code uses the rodio crate to play the music file and control the playback. It creates a SourceChain that can be paused and resumed, and a Sink that plays the SourceChain.

The SourceChain can be used to play a playlist of music files. You can add more tracks to the SourceChain using the append() method. The Sink has next() and previous() methods that can be used to play the next or previous track in the SourceChain, respectively.

You can customize this code to suit your needs. For example, you can add more tracks to the SourceChain, change the volume of the music, or handle keyboard events to control the playback.