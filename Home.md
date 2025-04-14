Welcome to the ai_-nh-nh-c wiki!
import React, { useState } from "react";
import { Button } from "@/components/ui/button";
import { Slider } from "@/components/ui/slider";
import * as Tone from "tone";

const instruments = {
  piano: "/samples/piano.mp3",
  guitar: "/samples/guitar.mp3",
  drum: "/samples/drum.mp3",
  flute: "/samples/flute.mp3",
  synth: "/samples/synth.mp3",
  bass: "/samples/bass.mp3"
};

export default function MusicEditor() {
  const [selected, setSelected] = useState("piano");
  const [volume, setVolume] = useState(0);
  const [pitch, setPitch] = useState(0);
  const [player, setPlayer] = useState(null);

  const handlePlay = async () => {
    await Tone.start();
    if (player) player.stop();

    const newPlayer = new Tone.Player({
      url: instruments[selected],
      volume: volume,
      playbackRate: Math.pow(2, pitch / 12),
      autostart: true
    }).toDestination();
    setPlayer(newPlayer);
  };

  const handleStop = () => {
    if (player) player.stop();
  };

  return (
    <div className="p-4 max-w-2xl mx-auto space-y-6">
      <h1 className="text-2xl font-bold">🎵 Music Editor</h1>

      <div>
        <label className="font-semibold">Chọn nhạc cụ:</label>
        <div className="grid grid-cols-3 gap-2 mt-2">
          {Object.keys(instruments).map((inst) => (
            <Button
              key={inst}
              variant={selected === inst ? "default" : "outline"}
              onClick={() => setSelected(inst)}
            >
              {inst}
            </Button>
          ))}
        </div>
      </div>

      <div>
        <label className="font-semibold">Âm lượng:</label>
        <Slider
          defaultValue={[0]}
          min={-20}
          max={10}
          step={1}
          onValueChange={(val) => setVolume(val[0])}
        />
      </div>

      <div>
        <label className="font-semibold">Giai điệu (Pitch):</label>
        <Slider
          defaultValue={[0]}
          min={-12}
          max={12}
          step={1}
          onValueChange={(val) => setPitch(val[0])}
        />
      </div>

      <div className="flex gap-4">
        <Button onClick={handlePlay}>▶️ Play</Button>
        <Button onClick={handleStop} variant="destructive">⏹ Stop</Button>
      </div>

      <div className="mt-8">
        <h2 className="font-bold text-lg">🧩 Sequencer (Coming Soon)</h2>
        <p className="text-sm text-muted">Bạn sẽ sớm có thể kéo-thả đoạn âm thanh tại đây để biên tập bài nhạc.</p>
      </div>
    </div>
  );
}