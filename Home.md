# R-VAE

This fork of the plugin by Nao Tokui provides functionality to overlay binary and ternary metric grids, so that modern music genres such as footwork, gqom, 2-step, trap, and others can be modeled and performed with RhythmVAE.

#### Variables

- `count_for_me x` -> `x` controls the looping on the Max side.
- `const LOOP_DURATION` controls the duration of the generated patterns


- `Max.addHandler` can be used to print things into Max console

#### Data Structure
- [ ] Change the data structure from 4 to 24 ppqn, that is 16 to 96 ppm (pulses per measure) -> This is now actually working. Things I changed:
    - `LOOP_DURATION` in `constants.js`
    - `getNoteIndexAndTimeshift` in `rhythmvae.js`
    ```javascript
        const unit = (60.0 / tempo) / 12.0; // the duration of 16th note
    ```

#### ToDo

- [x] Check why the last version opens in Ableton as audio instead of MIDI instrument -> This feature is controlled with the MaxMSP Project Inspector

- [ ] For some reason, tfjs_binding.node for MaxMSP must under folder `napi-v5`, while for M4L should be under `napi-v3`

- [ ] Plugin does not start at 1.1.0 when play back. Therefore, out of sync w/Ableton. -> I created a `RST` button the performer can press, a much better solution would be to have the plugin synchronized to Ableton transport somehow.

- [ ] Change `Shuffle` to `0`. Currently it says `0` but it is still valued `0.10`. Check it `grid_offset exhibits the same behaviour`.

- [ ] Implement more bars with double/triplet meter.








