
- `dotnet add package AudioSynth`
- `dotnet add package Plotly.NET --prerelease`
- `dotnet add package MathNet.Filtering`
- `dotnet add package SFML.Audio`

```FSHARP
open synthesizer

open System
open System.IO
open System.Threading
open Plotly.NET

module Main =

    let x = WaveGen.calcSquare 44100. 3. 440. 0.8

    let stream = File.Create(@"frequency.wav")
    save.write stream x
    PlaySynth.playSound ("frequency.wav" ,true ,float32(0.))
```
```FSHARP
open synthesizer

open System
open System.IO
open System.Threading
open Plotly.NET

module Main =

    let x = WaveGen.calcSquare 44100. 3. 440. 0.8
    let sound = Filters.echo x 0.8 0.5 1.

    let normalChart = Charts.makeCharts sound
    Chart.show normalChart
```
```FSHARP
open synthesizer


open System
open System.IO
open System.Threading
open Plotly.NET

module Main =
    let inputNote = [|
        ("G", 4., 0.8, 3.)
        ("B", 3., 0.9, 1.)
        ("F#", 3., 0.9, 1.0)
    |]

    let sound = NoteToHz.noteListToFloatList inputNote 44100.

    let stream = File.Create(@"frequency.wav")
    save.write stream sound
    PlaySynth.playSound ("frequency.wav" ,false ,float32(0.))
```