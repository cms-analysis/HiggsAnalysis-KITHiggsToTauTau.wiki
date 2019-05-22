# Variable Definitions:

- Primary vertex:
- [Reference point](https://github.com/cms-sw/cmssw/blob/09c3fce6626f70fd04223e7dacebf0b485f73f54/DataFormats/TrackReco/interface/TrackBase.h#L14-L15): position is the point of closest approach to the centre of CMS
- [Helix parameters](https://github.com/cms-sw/cmssw/blob/09c3fce6626f70fd04223e7dacebf0b485f73f54/DataFormats/TrackReco/interface/TrackBase.h#L17-L24): [
    - `qoverp = q / abs(p) = signed inverse of momentum [1/GeV]`
    - `lambda = pi/2 - polar angle at the given point`
    - `phi = azimuth angle at the given point`
    - `dxy = -vx*sin(phi) + vy*cos(phi) [cm]`
    - `dsz = vz*cos(lambda) - (vx*cos(phi)+vy*sin(phi))*sin(lambda) [cm]`