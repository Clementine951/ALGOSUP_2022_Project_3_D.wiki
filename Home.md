This library use **dotnet 5.X**.
It is use as an Audio synthesizer, it's made to create sound out of code.

Here is a list of all available function

Module WaveGen: 

- `WaveGen.calcSin sampleRate time frequency amplitude`

### Create a sine wave
**Inputs**
> - time: length of the wave
> - frequency: tone of the wave
> - amplitude: how hight will be the wave


***

- `WaveGen.calcSaw sampleRate time frequency amplitude`

### Create a sawtooth wave
**Inputs**
> - time: length of the wave
> - frequency: tone of the wave
> - amplitude: how hight will be the wave


***

- `WaveGen.calcTri sampleRate time frequency amplitude`

### Create a triangle wave
**Inputs**
> - time: length of the wave
> - frequency: tone of the wave
> - amplitude: how hight will be the wave


***
- `WaveGen.calcSquare sampleRate time frequency amplitude` 

### Create a square wave
**Inputs**
> - time: length of the wave
> - frequency: tone of the wave
> - amplitude: how hight will be the wave


***
***

Module noteToHz:

- `noteToHz.convert note octave`

### Convert a note to a frequency
**Inputs**
> - note: note in string
> - octave: octave of the note


***

- `noteToHz. noteListToFloatList inputNotes sampleRate`

### Convert a list of notes to a wave
**Inputs**
> - inputNotes: it need to be an array of parameters : (note * octave * amplitude * time)[]) 
> - sampleRate: Number of sample in 1 second


***
***


Module Filters

- `Filters.chords wave1 wave2`

### Mix 2 sounds together
**Inputs**
> - wave1: first wave to be mixed 
> - wave2: second wave to be mixed

***

- `Filters.amplitude wave multiplier`

### Change the amplitude of the wave
**Inputs**
> - wave1: first wave to be mixed 
> - wave2: second wave to be mixed

***
- `Filters.overdriven wave amplitude`

### Cut sound higher than a specified amplitude
**Inputs**
> - wave: wave to be procced 
> - amplitude: amplitude maximum 

***
- `Filters.reverb wave`

### Add reverb to a sound
**Inputs**
> - wave: first wave to be procced 

***
- `Filters.LowPass wave fCut order`

### Remove low frequency of a sound
**Inputs**
> - wave: wave to be procced
> - fCut: All frequency under the specified one will be removed
> - order: at which value should be set deleted values

***
- `Filters.highPass wave fCut order`

### Remove high frequency of a sound
**Inputs**
> - wave: wave to be procced
> - fCut: All frequency under the specified one will be removed
> - order: at which value should be set deleted values

***
- `Filters.BothPass wave fCut order`

### Remove high frequency and low frequency of a sound
**Inputs**
> - wave: wave to be procced
> - fCut: All frequency under the specified one will be removed
> - order: at which value should be set deleted values

***
- `Filters.flange wave`

### Add a flange effect to a sound
**Inputs**
> - wave: wave to be procced

***
- `Filters.echo wave delay amplification repeat`

### Add an echo to the sound
**Inputs**
> - wave: wave to be procced
> - delay: the time of silence between each echo
> - amplification: multiplier of amplitude for each echo
> - repeat: number of echo

***

- `Filters.amplitudeModulation wave amp freq`

### Add an amplitude modulation to the sound
**Inputs**
> - wave: wave to be procced
> - amp: multiplier for the amplitude
> - freq: frequency used for math calculation

***
- `frequencyModulation wave highFreq lowFreq`

### Add a frequency modulation to the sound
**Inputs**
> - wave: wave to be procced
> - highFreq: Highest frequency
> - LowFreq: Lowest frequency

***
- `Filters.bothModulation wave amp highFreq lowFreq`

### Add Frequency modulation and Amplitude Modulation
**Inputs**
> - wave: wave to be procced
> - amp: multiplier for the amplitude
> - highFreq: Highest frequency
> - lowFreq: Lowest frequency

***

