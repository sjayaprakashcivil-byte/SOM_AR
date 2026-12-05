SOM Touch Lab · Strength of Materials Laboratory, MGIT
© 2026 S.Jayaprakash Narayana, Department of Civil Engineering, MGIT, Hyderabad. All rights reserved.

Files (keep them together in this folder):
  index.html                    home page (open this first)
  touch-desk.html               Tension test: desk and phone version (finger, mouse or phone tilt)
  touch-ar.html                 Tension test in AR (phone, no marker): camera view on all phones,
                                'Place on a table' (WebXR) on Android
  touch-cantilever.html         Experiment 2 cantilever: desk and phone version
  touch-cantilever-ar.html      Experiment 2 cantilever over the phone camera
  touch-ssbeam.html             Experiment 3 simply supported beam: desk and phone version
  touch-ssbeam-ar.html          Experiment 3 simply supported beam over the phone camera
  touch-torsion.html            Experiment 4 torsion: desk and phone version
  touch-torsion-ar.html         Experiment 4 torsion over the phone camera
  touch-hardness.html           Experiment 5: hardness, Brinell + Rockwell (desk and phone)
  touch-hardness-ar.html        Experiment 5 over the phone camera (no marker)
  touch-spring.html             Experiment 6: closely coiled helical spring (desk and phone)
  touch-spring-ar.html          Experiment 6 over the phone camera (no marker)
  touch-concrete.html           Experiment 7: concrete cube compression (desk and phone)
  touch-concrete-ar.html        Experiment 7 over the phone camera
  touch-impact.html             Experiment 8: impact, Izod and Charpy (desk and phone)
  touch-impact-ar.html          Experiment 8 over the phone camera
  touch-shear.html              Experiment 9: double shear (desk and phone)
  touch-shear-ar.html           Experiment 9 over the phone camera
  touch-maxwell.html            Experiment 10: Maxwell's reciprocal theorem (desk and phone)
  touch-maxwell-ar.html         Experiment 10 over the phone camera
  touch-gauge.html              Experiment 11: electrical strain gauges (desk and phone)
  touch-gauge-ar.html           Experiment 11 over the phone camera
  touch-continuous.html         Experiment 12: continuous beam (desk and phone)
  touch-continuous-ar.html      Experiment 12 over the phone camera
  som-touch.css                 shared styles for Experiments 7–12
  som-kit.js                    shared page helpers for Experiments 7–12
  som-ar-kit.js                 shared camera-page helpers for Experiments 7–12
  som-torsion.js                torsion behaviour, shear-stress view, torque–twist graph
  som-spring.js                 spring behaviour, inside view (wire in torsion), load–deflection graph
  som-beam.js                   beam behaviour (cantilever / simply supported), inside view, load–deflection graph
  som-core.js                   shared material behaviour, vibration/sound, atom view and graph
  som-3d.js                     small 3-D engine used for the camera view (no outside library)

Desk version: double-click index.html; works offline.
AR version: open over HTTPS (GitHub Pages / Netlify) so the phone allows the camera. No printed marker.
The camera view works on every phone and needs no internet library. 'Place on a table' appears only on
Android phones with Chrome and Google Play Services for AR (it loads A-Frame from the internet).
Vibration works on Android phones; iPhones and laptops play sound only.
Link to the virtual lab: place this folder next to the "som-virtual-lab" folder so that the
"do the real test" links (../som-virtual-lab/index.html#e1) work.
