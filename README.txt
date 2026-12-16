SOM Touch Lab · Strength of Materials Laboratory · Civil Simulations
© 2026 S.Jayaprakash Narayana. All rights reserved.

Files (keep them together in this folder):
  index.html                    home page (open this first)
  touch-desk.html               Tension test: desk and phone version (finger, mouse or phone tilt)
  touch-ar.html                 Tension test over the phone camera (no marker); Place in room (AR) on Android
  touch-cantilever.html         cantilever: desk and phone version
  touch-cantilever-ar.html      cantilever over the phone camera
  touch-ssbeam.html             simply supported beam: desk and phone version
  touch-ssbeam-ar.html          simply supported beam over the phone camera
  touch-torsion.html            torsion: desk and phone version
  touch-torsion-ar.html         torsion over the phone camera
  touch-hardness.html           hardness, Brinell + Rockwell (desk and phone)
  touch-hardness-ar.html        hardness over the phone camera (no marker)
  touch-spring.html             closely coiled helical spring (desk and phone)
  touch-spring-ar.html          spring over the phone camera (no marker)
  touch-concrete.html           concrete cube compression (desk and phone)
  touch-concrete-ar.html        concrete cube over the phone camera
  touch-impact.html             impact, Izod and Charpy (desk and phone)
  touch-impact-ar.html          impact over the phone camera
  touch-shear.html              double shear (desk and phone)
  touch-shear-ar.html           double shear over the phone camera
  touch-maxwell.html            Maxwell's reciprocal theorem (desk and phone)
  touch-maxwell-ar.html         Maxwell's theorem over the phone camera
  touch-gauge.html              electrical strain gauges (desk and phone)
  touch-gauge-ar.html           strain gauges over the phone camera
  touch-continuous.html         continuous beam (desk and phone)
  touch-continuous-ar.html      continuous beam over the phone camera
  som-touch.css                 shared styles for the newer experiment pages
  som-kit.js                    shared page helpers for the newer experiment pages
  som-ar-kit.js                 shared camera-page helpers for the newer experiment pages
  som-torsion.js                torsion behaviour, shear-stress view, torque–twist graph
  som-spring.js                 spring behaviour, inside view (wire in torsion), load–deflection graph
  som-beam.js                   beam behaviour (cantilever / simply supported), inside view, load–deflection graph
  som-core.js                   shared material behaviour, vibration/sound, atom view and graph
  som-3d.js                     small 3-D engine used for the camera view (no outside library)
  som-xr.js                     AR (beta): Place in room on Android phones with WebXR
  touch-instruments.html        measuring instruments: vernier caliper and dial gauge
  site-cases.html               site cases – scenario-based learning
  cases.js, som-cases.js        site-case engine and the three SOM cases

Desk version: double-click index.html; works offline.
AR version: open over HTTPS (GitHub Pages / Netlify) so the phone allows the camera. No printed marker.
The camera view works on every phone and needs no internet library. 'Place on a table' appears only on
Android phones with Chrome and Google Play Services for AR (it loads A-Frame from the internet).
Vibration works on Android phones; iPhones and laptops play sound only.
Link to the virtual lab: place this folder next to the "som-virtual-lab" folder so that the
"do the real test" links (../som-virtual-lab/index.html#e1) work.
