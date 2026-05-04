# MythTech Extractor — Session Log

Full record of changes, investigations, and new code from this development session.

---

## 1. `-o` Overwrite Switch in `myth_extract.cpp`

**Requirement:** By default, skip files that already exist. Add a `-o` flag to force overwrite.

**Changes to `myth_extract.cpp`:**

Added after the `#include` block at the top of the file:

```cpp
#ifdef _WIN32
#include <io.h>
#define F_OK 0
#define access _access
#else
#include <unistd.h>
#endif

static bool g_overwrite = false;

static bool skipExisting(const char* path)
{
    if (g_overwrite) return false;
    if (access(path, F_OK) == 0) {
        printf("  Skipping (exists): %s\n", path);
        return true;
    }
    return false;
}
```

Updated `main()` to parse the optional `-o` flag before the positional arguments:

```cpp
int argBase = 1;
if (argc > 1 && strcmp(argv[1], "-o") == 0) { g_overwrite = true; argBase = 2; }
if (argc - argBase < 2) { usage(argv[0]); return 1; }
const char* tagsPath = argv[argBase];
const char* meshTag  = argv[argBase + 1];
```

Added `skipExisting()` guards at the top of each output-writing function:
- `writeBMP8` — returns `true` on skip (so the `if(!writeBMP()) return 1` abort path is not triggered)
- `writeBMP24` — same
- `savePlugHdr` — returns `false` on skip (caller prints "Saved:" only when `true`)
- `saveRawBlob` — returns `false` on skip
- `extractItemTypes`, `extractItemList`, `writeManifest`, `extractStli` — all check `skipExisting()` at top

---

## 2. Color Blend Table: Rename + Investigation

### Background

The tag previously called "clut" is actually a **256×256 color blend table**: `table[i][j]` is the palette index of the color closest to the 50/50 blend of palette entries `i` and `j`. It is used by the engine for 8-bit alpha compositing.

It does **not** need to be extracted by default because it must be regenerated whenever the texture palette changes — it is derived data.

### Investigation: Is the first row/column an identity or blended?

Mitch suspected the first row/column might be a bug in `putTexture.cpp`. We verified against an actual Bungie-shipped map (`00tm`).

**`putTexture.cpp` logic (lines 114–118):**
```cpp
for (x = 0; x < 256; x++)           // first row: write 0..255 directly
    FilePutChar(x, thePlugFileRef);

for (y = 1; y < 256; y++) {
    FilePutChar(y, thePlugFileRef);  // first column: write y directly
    for (x = 1; x < 256; x++) {
        // find palette index nearest to avg(pal[x], pal[y])
        ...
        FilePutChar(colorMapByte, thePlugFileRef);
    }
}
```

**Findings from actual Bungie data:**
- Row 0: `table[0][x] == x` for all x → identity ✓
- Col 0: `table[y][0] == y` for all y → identity ✓
- Diagonal: `table[i][i] == i` → identity ✓
- Symmetric: `table[i][j] == table[j][i]` ✓

**Conclusion:** This is correct and intentional. `table[0][x] == x` means "blending anything with color 0 (transparent/black) gives back that color unchanged" — a sensible identity for alpha compositing. **Not a bug.**

The interior values don't naively match nearest-color-to-50%-average because the table was computed from the **pre-quantization** palette (the stored palette is post-quantization with rounding).

### Code change

Removed `extractClut()` from the main extraction pipeline. Replaced with a reference-only function documenting the format:

```cpp
// Key properties confirmed by inspection of Bungie-shipped maps:
//   - The table is symmetric: table[i][j] == table[j][i]
//   - The diagonal is identity: table[i][i] == i
//   - Row 0 and column 0 are identity: table[0][x]==x, table[y][0]==y
//   - Interior values reflect the palette at the time the table was
//     generated (before final palette quantisation)
static bool readColorBlendTable(FILE* f, long dot256Offset,
                                 std::vector<uint8_t>& tableOut, int& rowsOut)
```

The function is present for reference and future use but is **not called from `main()`**.

---

## 3. Edit Tool Truncation — `tools/patch.py`

**Problem:** The Edit tool silently truncates files at approximately 58 KB. `myth_extract.cpp` is ~58 KB. Every Edit call on it would corrupt the file by cutting off the end of `main()`, losing `return 0;\n}` and sometimes more.

**Symptoms observed:**
- Compilation failures with "unexpected end of file"
- Duplicate content appearing after the closing brace (when a bash `cat >>` append ran after the system had already restored the file)
- `grep` exit code 1 mistaken for compile errors (grep returns 1 when no lines match — i.e., no errors)

**Fix: `tools/patch.py`** — an atomic find-replace script with no size limits.

**Full source — `tools/patch.py`:**

```python
#!/usr/bin/env python3
"""
patch.py — safe find-replace for large source files.

Usage:
    python3 patch.py <file> <old_file> <new_file> [--all]

    <file>      Source file to edit in-place.
    <old_file>  File containing the exact text to find.
    <new_file>  File containing the replacement text.
    --all       Replace every occurrence (default: exactly one, error otherwise).

Exit codes:  0 success  1 old string not found  2 ambiguous (>1 hit, --all not given)

Typical workflow from bash:
    cat > /tmp/old.txt << 'ENDOLD'
    ...exact text to replace...
    ENDOLD

    cat > /tmp/new.txt << 'ENDNEW'
    ...replacement text...
    ENDNEW

    python3 tools/patch.py tfl/myth_extract.cpp /tmp/old.txt /tmp/new.txt
"""
import sys, os

def die(code, msg):
    print(f"patch.py: {msg}", file=sys.stderr)
    sys.exit(code)

def main():
    args = sys.argv[1:]
    replace_all = '--all' in args
    args = [a for a in args if a != '--all']

    if len(args) != 3:
        print(__doc__)
        sys.exit(1)

    target, old_path, new_path = args

    if not os.path.exists(target):  die(1, f"target not found: {target}")
    if not os.path.exists(old_path): die(1, f"old_file not found: {old_path}")
    if not os.path.exists(new_path): die(1, f"new_file not found: {new_path}")

    with open(target, 'r', encoding='utf-8', newline='') as f:
        content = f.read()
    with open(old_path, 'r', encoding='utf-8', newline='') as f:
        old = f.read()
    with open(new_path, 'r', encoding='utf-8', newline='') as f:
        new = f.read()

    count = content.count(old)
    if count == 0:
        die(1, f"old string not found in {target}")
    if count > 1 and not replace_all:
        die(2, f"old string found {count} times — use --all or make it more specific")

    result = content.replace(old, new) if replace_all else content.replace(old, new, 1)

    # Write atomically via a temp file alongside the target
    tmp = target + '.patch_tmp'
    with open(tmp, 'w', encoding='utf-8', newline='') as f:
        f.write(result)
    os.replace(tmp, target)

    n = count if replace_all else 1
    print(f"OK: replaced {n} occurrence(s) in {target}  ({len(content)} -> {len(result)} bytes)")

if __name__ == '__main__':
    main()
```

**Workflow for all future edits to `myth_extract.cpp`:**
```bash
cat > /tmp/old.txt << 'ENDOLD'
...exact text to replace...
ENDOLD

cat > /tmp/new.txt << 'ENDNEW'
...replacement text...
ENDNEW

python3 tools/patch.py tfl/myth_extract.cpp /tmp/old.txt /tmp/new.txt
```

---

## 4. `colour` → `color` Rename (All Files)

All instances of `colour` / `Colour` replaced with `color` / `Color` across the codebase, including filenames.

### Source file changes

| File | Replacements |
|------|-------------|
| `myth_extract.cpp` | 21 replacements |
| `myth_assemble.cpp` | 9 replacements |
| `myth_extract_tmp.cpp` | 22 replacements |

The step renaming in `myth_extract.cpp` `main()` output was also updated (old step 6→5 for screens, 7→6, etc.) since the clut extraction step was removed.

### File renames

| Old path | New path |
|----------|----------|
| `extractor/99mc/terrain/colour.bmp` | `extractor/99mc/terrain/color.bmp` |
| `extractor/99mc/terrain/colour.bm_` | `extractor/99mc/terrain/color.bm_` |
| `extractor/99mc/terrain/xcolour.bmp` | `extractor/99mc/terrain/xcolor.bmp` |
| `extractor/mala/terrain/colour.bmp` | `extractor/mala/terrain/color.bmp` |
| `outputs/00tm/terrain/colour.bmp` | `outputs/00tm/terrain/color.bmp` |
| MythTech mirror copies | same renames applied |

---

## 5. OBJ → Terrain Mesh Import: Slope Formula Investigation

### Context

`myth_mesh.cpp` exports the terrain grid as a Wavefront OBJ. The goal was to write the reverse: `myth_mesh_import.cpp`, which reads a modified OBJ and patches the heights back into `raw/mesh_tag.bin`.

The complication is the **slope bytes**: each 8-byte grid entry contains two precomputed slope-magnitude bytes (one per triangle in the cell) that the engine uses for lighting/shading. These must be recomputed from the new heights, but the exact Myth engine formula is not documented.

### Grid / mesh structure (confirmed)

```
meshHeader (1024 bytes from tag start):
  [+8]   int16 BE   meshWidth   (tile columns)
  [+10]  int16 BE   meshHeight  (tile rows)
  [+16]  int32 BE   meshLength  (gridData byte count)
  [+24]  int32 BE   meshOffset  (offset from tag start to gridData)

gridData: meshW*16 × meshH*16 entries, 8 bytes each:
  [+0]  int16 BE   height
  [+2]  uint8      slope_tri0   (upper-left triangle)
  [+3]  uint8      slope_tri1   (lower-right triangle)
  [+4]  uint8      water
  [+5]  uint8      passability  (lo nibble = tri0 type, hi = tri1 type)
  [+6]  uint8      unk1
  [+7]  uint8      unk2

Triangle topology (anti-diagonal split):
  Tri 0 (upper-left):  [row][col], [row][col+1], [row+1][col]
  Tri 1 (lower-right): [row][col+1], [row+1][col+1], [row+1][col]

Note: myth_mesh.cpp OBJ faces use the MAIN diagonal for smooth Blender
shading — this differs from the slope byte triangle topology.
```

### Test map: `00tm` (Bungie-shipped, A Long Awaited Party)

- Grid: 48 × 48 (meshW=3, meshH=3), 3935 interior cells with slope data

### Formulas tested

For each cell (row, col), four gradient-magnitude formulas were tested against the stored `slope_tri0` bytes, with the best scaling factor found by least-squares optimisation:

| Formula | Factor | Match ±1 | Mean Error |
|---------|--------|----------|------------|
| maxedge: `max(|dR|, |dD|)` | 10.864 | 458/3935 (11.6%) | 15.03 |
| 1step: `sqrt(dR² + dD²)` | 12.304 | 430/3935 (10.9%) | 15.27 |
| central diff | 8.700 | 430/3935 (10.9%) | 15.27 |
| diagonal | 9.077 | 326/3935 (8.3%) | 16.55 |

Where `dR = h[row][col+1] - h[row][col]` and `dD = h[row+1][col] - h[row][col]`.

### Conclusion

No simple per-cell gradient formula closely matches the stored values (~12% match within ±1, mean error ~15). The Pearson r between computed gradient magnitude and stored slope bytes is ~0.8, so there is a correlation, but the Bungie values were likely generated from a pre-quantization stage of the asset pipeline that is not recoverable from the final height data alone.

**Decision:** Implement the import tool with the best available formula (`sqrt(dR² + dD²) / 11`) and document the approximation clearly. Slopes will be visually approximate on steep terrain.

---

## 6. New Tool: `myth_mesh_import.cpp`

Reads a Wavefront OBJ (produced by `myth_mesh`, edited in Blender or similar) and patches the height and slope data back into `raw/mesh_tag.bin`. Water, passability, and unknown bytes are preserved from the original.

**Usage:**
```
myth_mesh_import <tag_folder> <input.obj> [heightscale]

  tag_folder   <tag>/ directory from myth_extract
               (must contain raw/mesh_tag.bin and manifest.json)
  input.obj    Modified OBJ from myth_mesh
  heightscale  Scale used when exporting (default: 0.002)
```

**Typical workflow:**
```bash
# 1. Extract
./myth_extract tags.gor sega

# 2. Export terrain mesh
./myth_mesh tags.gor sega sega/sega.obj

# 3. Edit sega/sega.obj in Blender (move vertices on Y axis)

# 4. Import modified heights back
./myth_mesh_import sega sega/sega.obj

# 5. Rebuild plugin
./myth_assemble sega sega_modified.gor
```

### Slope approximation formulas used

```
slope_tri0[r][c] = clamp(sqrt(dR² + dD²) / 11, 0, 255)
slope_tri1[r][c] = clamp(sqrt(dRB² + dDB²) / 11, 0, 255)

where (all heights in raw int16 Myth units):
  dR  = h[r][c+1]   - h[r][c]      right edge, top-left triangle
  dD  = h[r+1][c]   - h[r][c]      down  edge, top-left triangle
  dRB = h[r+1][c+1] - h[r+1][c]    right edge, bottom-right triangle
  dDB = h[r+1][c+1] - h[r][c+1]    down  edge, bottom-right triangle
```

Border cells (last row or column) have no right/lower neighbour; their slope bytes are set to 0.

### Full source

```cpp
// myth_mesh_import.cpp
// Reads a Wavefront OBJ (exported by myth_mesh) and patches the height
// and slope data back into the raw mesh tag binary produced by myth_extract.
//
// Usage:
//   myth_mesh_import <tag_folder> <input.obj> [heightscale]
//
//   tag_folder   <tag>/ directory produced by myth_extract
//                  Must contain raw/mesh_tag.bin and manifest.json.
//   input.obj    Modified OBJ file (from myth_mesh, edited in Blender etc.)
//   heightscale  Vertical scale that was used when exporting (default: 0.002)
//                Must match the value used with myth_mesh.
//
// Reads raw/mesh_tag.bin, patches height and slope bytes from the OBJ,
// and writes raw/mesh_tag.bin back in-place.  Water, passability, and
// unknown bytes are preserved from the original.
//
// After running this tool, use myth_assemble to rebuild the .gor plugin:
//   myth_assemble <tag_folder> output.gor
//
// Slope approximation:
//   Myth precomputes a slope-magnitude byte for each of the two triangles
//   in every grid cell.  The exact engine formula is not publicly documented.
//   This tool uses:
//
//     slope_tri0[r][c] = clamp(sqrt(dR^2 + dD^2) / 11, 0, 255)
//     slope_tri1[r][c] = clamp(sqrt(dRB^2 + dDB^2) / 11, 0, 255)
//
//   where all heights are raw int16 Myth units and:
//     dR  = h[r][c+1] - h[r][c]         right edge, top-left triangle
//     dD  = h[r+1][c] - h[r][c]         down  edge, top-left triangle
//     dRB = h[r+1][c+1] - h[r+1][c]     right edge, bottom-right triangle
//     dDB = h[r+1][c+1] - h[r][c+1]     down  edge, bottom-right triangle
//
//   Empirically ~12% of Bungie-original values match within ±1 of this
//   formula.  The Bungie originals were generated from an earlier,
//   pre-quantisation stage of the asset pipeline and cannot be perfectly
//   reconstructed from the final height data alone.
//
// Grid/triangle topology (from GridPoint documentation in myth_mesh.cpp):
//   Each grid square is split with the anti-diagonal (top-right -> bottom-left):
//     Triangle 0 (upper-left):  [r][c], [r][c+1], [r+1][c]
//     Triangle 1 (lower-right): [r][c+1], [r+1][c+1], [r+1][c]
//   Note: the OBJ face topology uses the main diagonal for smooth shading
//   in Blender, but the slope bytes follow the anti-diagonal convention above.

#include <cstdio>
#include <cstdlib>
#include <cstring>
#include <cstdint>
#include <cmath>
#include <vector>
#include <string>
#include <algorithm>

// ---------------------------------------------------------------------------
// Endian helpers
// ---------------------------------------------------------------------------
static uint16_t swap16(uint16_t n){ return (uint16_t)((n>>8)|(n<<8)); }
static int16_t readBE16s(const uint8_t* b, size_t o){
    uint16_t v; memcpy(&v,b+o,2); return (int16_t)swap16(v);
}
static void writeBE16s(uint8_t* b, size_t o, int16_t v){
    uint16_t u=(uint16_t)v;
    b[o]=(uint8_t)(u>>8); b[o+1]=(uint8_t)(u&0xFF);
}

// ---------------------------------------------------------------------------
// File helpers
// ---------------------------------------------------------------------------
static std::vector<uint8_t> readFile(const std::string& path){
    FILE* f=fopen(path.c_str(),"rb");
    if(!f) return {};
    fseek(f,0,SEEK_END); long sz=ftell(f); rewind(f);
    if(sz<=0){ fclose(f); return {}; }
    std::vector<uint8_t> buf((size_t)sz);
    if(fread(buf.data(),1,(size_t)sz,f)!=(size_t)sz){ fclose(f); return {}; }
    fclose(f); return buf;
}
static bool writeFile(const std::string& path, const std::vector<uint8_t>& data){
    FILE* f=fopen(path.c_str(),"wb");
    if(!f){ fprintf(stderr,"Cannot write: %s\n",path.c_str()); return false; }
    bool ok=(fwrite(data.data(),1,data.size(),f)==data.size());
    fclose(f);
    return ok;
}

// ---------------------------------------------------------------------------
// Minimal JSON int reader (same approach as myth_assemble)
// ---------------------------------------------------------------------------
static int jsonInt(const std::string& j, const std::string& key, int def=0){
    for(const char* sep : {"\": ", "\":"}) {
        std::string needle="\""+key+sep;
        size_t pos=j.find(needle);
        if(pos==std::string::npos) continue;
        pos+=needle.size();
        while(pos<j.size()&&(j[pos]==' '||j[pos]=='\t')) pos++;
        if(pos>=j.size()) continue;
        bool neg=(j[pos]=='-'); if(neg) pos++;
        int val=0; bool got=false;
        while(pos<j.size()&&j[pos]>='0'&&j[pos]<='9'){val=val*10+(j[pos]-'0');pos++;got=true;}
        if(!got) continue;
        return neg?-val:val;
    }
    return def;
}

// ---------------------------------------------------------------------------
// Manifest (subset we need)
// ---------------------------------------------------------------------------
struct Manifest {
    int meshWidth=0, meshHeight=0;
    int meshOffset=1024;  // offset from start of tag binary to grid data
};
static bool readManifest(const std::string& path, Manifest& m){
    auto raw=readFile(path);
    if(raw.empty()){ fprintf(stderr,"Cannot read: %s\n",path.c_str()); return false; }
    std::string j(raw.begin(),raw.end());
    m.meshWidth   = jsonInt(j,"width",0);
    m.meshHeight  = jsonInt(j,"height",0);
    m.meshOffset  = jsonInt(j,"mesh_header_size",1024);
    return m.meshWidth>0 && m.meshHeight>0;
}

// ---------------------------------------------------------------------------
// OBJ vertex parser
//
// myth_mesh writes vertices as:
//   v X Y Z
// where:
//   X = col - halfW       (halfW = (gridW-1)/2.0)
//   Y = height * hs
//   Z = -(row - halfH)    (halfH = (gridH-1)/2.0)
//
// So:
//   col = round(X + halfW)
//   row = round(-Z + halfH)
//   height_raw = round(Y / hs)
// ---------------------------------------------------------------------------
static bool parseOBJ(const std::string& path, float hs,
                     int gridW, int gridH,
                     std::vector<int16_t>& heightsOut)
{
    FILE* f=fopen(path.c_str(),"r");
    if(!f){ fprintf(stderr,"Cannot open OBJ: %s\n",path.c_str()); return false; }

    float halfW=(float)(gridW-1)*0.5f;
    float halfH=(float)(gridH-1)*0.5f;
    int total=gridW*gridH;
    heightsOut.assign(total,0);
    std::vector<bool> filled(total,false);

    int vCount=0, mapped=0, clampedH=0;
    char line[256];
    while(fgets(line,sizeof(line),f)){
        if(line[0]!='v'||line[1]!=' ') continue;   // only 'v X Y Z' lines
        float x,y,z;
        if(sscanf(line+2,"%f %f %f",&x,&y,&z)!=3) continue;
        vCount++;

        int col=(int)roundf(x+halfW);
        int row=(int)roundf(-z+halfH);
        if(col<0||col>=gridW||row<0||row>=gridH){
            fprintf(stderr,"  Warning: vertex out of range: v %g %g %g -> (%d,%d)\n",
                    x,y,z,row,col);
            continue;
        }
        float hf=y/hs;
        int16_t h;
        if(hf<-32768.0f){ h=-32768; clampedH++; }
        else if(hf>32767.0f){ h=32767; clampedH++; }
        else h=(int16_t)roundf(hf);

        int idx=row*gridW+col;
        heightsOut[idx]=h;
        filled[idx]=true;
        mapped++;
    }
    fclose(f);

    int missing=0;
    for(int i=0;i<total;i++) if(!filled[i]) missing++;

    printf("  OBJ vertices: %d read, %d mapped to grid (%d missing, %d height-clamped)\n",
           vCount,mapped,missing,clampedH);
    if(missing>0){
        fprintf(stderr,"  Warning: %d grid points not covered by OBJ vertices.\n",missing);
        fprintf(stderr,"  Heights for those points default to 0.\n");
    }
    return mapped>0;
}

// ---------------------------------------------------------------------------
// Slope computation
// ---------------------------------------------------------------------------
static const float SLOPE_FACTOR = 11.0f;

static uint8_t slopeByte(float mag){
    float v=mag/SLOPE_FACTOR;
    if(v<0.0f) v=0.0f;
    if(v>255.0f) v=255.0f;
    return (uint8_t)roundf(v);
}

static void computeSlopes(const std::vector<int16_t>& h, int gridW, int gridH,
                           std::vector<uint8_t>& s0, std::vector<uint8_t>& s1)
{
    int total=gridW*gridH;
    s0.assign(total,0);
    s1.assign(total,0);
    auto H=[&](int r,int c)->float{ return (float)h[r*gridW+c]; };
    for(int r=0;r<gridH-1;r++){
        for(int c=0;c<gridW-1;c++){
            float dR  = H(r,c+1)  - H(r,c);
            float dD  = H(r+1,c)  - H(r,c);
            float dRB = H(r+1,c+1)- H(r+1,c);
            float dDB = H(r+1,c+1)- H(r,c+1);
            s0[r*gridW+c] = slopeByte(sqrtf(dR*dR + dD*dD));
            s1[r*gridW+c] = slopeByte(sqrtf(dRB*dRB + dDB*dDB));
        }
    }
}

// ---------------------------------------------------------------------------
// Patch the raw mesh binary in-place
// ---------------------------------------------------------------------------
static int patchMesh(std::vector<uint8_t>& meshBin, int meshOffset, int gridW, int gridH,
                      const std::vector<int16_t>& newH,
                      const std::vector<uint8_t>& s0,
                      const std::vector<uint8_t>& s1)
{
    int total=gridW*gridH;
    int hChanged=0, sChanged=0;
    for(int i=0;i<total;i++){
        size_t off=(size_t)meshOffset+(size_t)i*8;
        if(off+7>=meshBin.size()) break;

        int16_t oldH=readBE16s(meshBin.data(),off);
        if(oldH!=newH[i]){ writeBE16s(meshBin.data(),off,newH[i]); hChanged++; }

        if(meshBin[off+2]!=s0[i]){ meshBin[off+2]=s0[i]; sChanged++; }
        if(meshBin[off+3]!=s1[i]){ meshBin[off+3]=s1[i]; sChanged++; }
        // Bytes 4-7 (water, passability, unk1, unk2) preserved
    }
    printf("  Height bytes changed:   %d / %d\n",hChanged,total);
    printf("  Slope bytes changed:    %d / %d (approx; may differ from Bungie originals)\n",
           sChanged,total*2);
    return hChanged;
}

// ---------------------------------------------------------------------------
// Usage / entry point
// ---------------------------------------------------------------------------
static void usage(const char* prog){
    fprintf(stderr,
        "Myth: The Fallen Lords -- Terrain Mesh Importer\n\n"
        "Usage:\n"
        "  %s <tag_folder> <input.obj> [heightscale]\n\n"
        "  tag_folder   <tag>/ directory from myth_extract\n"
        "               (must contain raw/mesh_tag.bin and manifest.json)\n"
        "  input.obj    Modified OBJ from myth_mesh (edited in Blender etc.)\n"
        "  heightscale  Scale used when exporting (default: 0.002)\n\n"
        "Patches raw/mesh_tag.bin in-place with new heights and recomputed slopes.\n"
        "Water, passability, and unknown bytes are preserved.\n\n"
        "After importing, run myth_assemble to rebuild the .gor:\n"
        "  myth_assemble <tag_folder> output.gor\n",
        prog);
}

int main(int argc, char* argv[]){
    if(argc<3){ usage(argv[0]); return 1; }

    std::string folder=argv[1];
    while(!folder.empty()&&(folder.back()=='/'||folder.back()=='\\'))
        folder.pop_back();

    std::string objPath=argv[2];
    float hs=(argc>=4)?(float)atof(argv[3]):0.002f;
    if(hs<=0.0f){ fprintf(stderr,"Error: heightscale must be positive\n"); return 1; }

    std::string manifestPath = folder+"/manifest.json";
    std::string binPath      = folder+"/raw/mesh_tag.bin";

    printf("Myth Terrain Mesh Importer\n==========================\n");
    printf("Tag folder:   %s\n",folder.c_str());
    printf("OBJ:          %s\n",objPath.c_str());
    printf("Height scale: %.6f\n\n",hs);

    printf("Step 1: Reading manifest...\n");
    Manifest mf;
    if(!readManifest(manifestPath,mf)) return 1;
    int gridW=mf.meshWidth*16, gridH=mf.meshHeight*16;
    printf("  Mesh tiles:  %d x %d\n",mf.meshWidth,mf.meshHeight);
    printf("  Grid points: %d x %d = %d\n",gridW,gridH,gridW*gridH);
    printf("  Grid offset: %d bytes from tag start\n\n",mf.meshOffset);

    printf("Step 2: Reading %s...\n",binPath.c_str());
    std::vector<uint8_t> meshBin=readFile(binPath);
    if(meshBin.empty()){ fprintf(stderr,"Cannot read: %s\n",binPath.c_str()); return 1; }
    int expectedGridBytes=gridW*gridH*8;
    long actualGridBytes=(long)meshBin.size()-(long)mf.meshOffset;
    printf("  File size:   %zu bytes\n",meshBin.size());
    printf("  Grid bytes:  %ld actual, %d expected  %s\n\n",
           actualGridBytes,expectedGridBytes,
           actualGridBytes>=expectedGridBytes?"OK":"WARNING: smaller than expected");

    printf("Step 3: Parsing OBJ vertices...\n");
    std::vector<int16_t> newHeights;
    if(!parseOBJ(objPath,hs,gridW,gridH,newHeights)) return 1;
    int16_t hmin=newHeights[0], hmax=newHeights[0];
    for(auto v:newHeights){ hmin=std::min(hmin,v); hmax=std::max(hmax,v); }
    printf("  Height range: %d .. %d (raw units)\n\n",hmin,hmax);

    printf("Step 4: Computing slope bytes (approx. sqrt(dR^2+dD^2)/%.0f)...\n",SLOPE_FACTOR);
    std::vector<uint8_t> s0,s1;
    computeSlopes(newHeights,gridW,gridH,s0,s1);
    printf("\n");

    printf("Step 5: Patching binary...\n");
    patchMesh(meshBin,mf.meshOffset,gridW,gridH,newHeights,s0,s1);
    printf("\n");

    printf("Step 6: Writing %s...\n",binPath.c_str());
    if(!writeFile(binPath,meshBin)){
        fprintf(stderr,"Write failed.\n"); return 1;
    }
    printf("  Written: %zu bytes\n\n",meshBin.size());

    printf("Done.\n");
    printf("  Next step: myth_assemble %s output.gor\n\n",folder.c_str());
    printf("Note: slope bytes are approximated (~12%% match vs Bungie originals).\n");
    printf("Visual slope artefacts are expected on steep terrain.\n");
    return 0;
}
```

---

## 7. Build Notes

All tools compile clean with:
```bash
g++ -std=c++17 -O2 -Wall -Wextra -o <tool> <tool>.cpp -lm
```

No external dependencies. Tested on Linux (GCC) and Windows (MSVC/MinGW).

**Tools in this repo:**

| Binary | Source | Purpose |
|--------|--------|---------|
| `myth_extract` | `myth_extract.cpp` | Extract all assets from a map's .gor |
| `myth_assemble` | `myth_assemble.cpp` | Reassemble assets back into a .gor plugin |
| `myth_mesh` | `myth_mesh.cpp` | Export terrain grid to Wavefront OBJ |
| `myth_mesh_import` | `myth_mesh_import.cpp` | Import modified OBJ back into mesh binary |
| _(script)_ | `tools/patch.py` | Safe atomic find-replace for large source files |

---

## 8. Known Limitations / Future Work

- **Slope bytes are approximate.** The `~12%` match against Bungie originals means slope-dependent lighting and physics may look slightly different on modified terrain, particularly on steep slopes. The exact engine formula was not reverse-engineered.
- **myth_assemble `--edit` height patching** patches heights from a greyscale BMP. `myth_mesh_import` provides an alternative (and more precise) OBJ-based height import path. The two approaches can coexist.
- **Color blend table regeneration** — `readColorBlendTable()` is present in `myth_extract.cpp` as a reference function but `putTexture.cpp` in `MythTech/Modules/insertion/` contains the original generation code if needed.

---

## 9. Myth II Status (Current Baseline)

Myth II support is now working end-to-end for normal terrain editing.

### Working Myth II tools

| Binary | Source | Purpose |
|--------|--------|---------|
| `myth2_dump` | `myth2_dump.cpp` | List tags in Myth II `dng2` / `mth2` files |
| `myth2_extract` | `myth2_extract.cpp` | Extract a Myth II map folder from install tags |
| `myth2_mesh` | `myth2_mesh.cpp` | Export Myth II terrain to Wavefront OBJ |
| `myth2_mesh_import` | `myth2_mesh_import.cpp` | Patch Myth II OBJ heights back into `raw/mesh_tag.bin` |
| `myth2_assemble` | `myth2_assemble.cpp` | Rebuild a Myth II `dng2` plugin |
| `myth2_mesh_diff` | `myth2_mesh_diff.cpp` | Compare mesh fields against another mesh or plugin |
| `myth2_mesh_dump` | `myth2_mesh_dump.cpp` | Dump per-cell Myth II mesh fields |
| `myth2_mesh_summary` | `myth2_mesh_summary.cpp` | Group repeated wet-cell / flag patterns |

### Confirmed safe Myth II edit path

`myth2_assemble --edit` now safely round-trips:

- OBJ terrain heights, when an OBJ is explicitly passed or auto-detected
- `terrain/terrain.bmp`
- `terrain/passability.bmp`
- `terrain/water.bmp` in **flags/types only** mode
- `strings/name.txt`
- pregame / overhead / postgame `.bmp` screens

This path was verified against `85gy` with:

- `myth2_mesh_diff` reporting **zero** cell differences for a normal rebuild
- `myth2_mesh_summary` reporting identical wet-cell pattern summaries between source and rebuilt plugin

### Important Myth II water findings

- `water.bmp` is a valid edit surface for **water placement/type flags**
- the safe/default path is effectively the old experimental `--water-flags` path
- unchanged `water.bmp` now round-trips with **zero** mesh differences
- `--water` is still experimental and performs additional `media_height` changes
- the embossed / raised-water problem came from the `media_height` write path, not from OBJ or terrain height changes
- `physical_height` remained unchanged in all water experiments
- `render_height` did **not** change in the tested `--water` path; the visible corruption tracked `media_height`

### Current CLI behavior in `myth2_assemble`

- `--edit`
  - includes safe flags-only `water.bmp` insertion by default
- `--water`
  - enables the full experimental water path with `media_height` writes
- `--water-flags`
  - explicitly selects the safe flags-only path
- `--mask`
  - still experimental

### Animation / reflection status

Current state:

- `terrain/animation.bmp` is the exported view of the animated-media bit
- the old `watermask.bmp` name has been retired from the active Myth II workflow
- `--mask` still exists as the experimental importer switch, but it now reads `animation.bmp`
- `terrain/reflection.bmp` is a separate exported view of the reflection bit
- on `85gy`, reflection is a superset of wet areas
- full writeback behavior for animation/reflection is still not decoded well enough for a normal default path

### Layer bundle status

`myth2_extract` now writes a layered-friendly bundle in `layers/`:

- `01_terrain.bmp`
- `02_passability.bmp`
- `03_water.bmp`
- `04_animation.bmp`
- `05_shadow.bmp`
- `06_reflection.bmp`
- `10_overhead.bmp`
- `11_pregame.bmp`
- `12_postgame.bmp`
- `20_name.txt`
- `manifest.txt`

`myth2_assemble --edit` now prefers the primary edit paths (`terrain/`, `screens/`, `strings/`) and uses these `layers/` files only as fallback when the primary files are missing.

### Remaining Myth II work

- decode a correct editable model for full water surface behavior:
  - `media_height`
  - relationship between wet area, animation bit, and reflection bit
  - any shoreline / partial-water rules beyond the safe flag path
- determine whether any additional flag or per-cell field affects calm vs animated water presentation beyond what is already exposed in summaries

### Resume Here

If resuming later, assume the current safe Myth II path is:

```powershell
.\Release\myth2_assemble.exe .\85gy .\85gy_plugin --edit
```

Current verified conclusions:

- `myth2_mesh_diff` and `myth2_mesh_summary` both verified that the safe/default rebuild path preserves the original mesh state when no assets are changed
- `terrain/water.bmp` now round-trips safely in **flags/types only** mode under normal `--edit`
- the embossed / raised-water problem came from the full experimental `--water` path, specifically `media_height` changes
- `terrain/animation.bmp` is the correct name for the exported animated-media bit layer
- the animated-media bit is now understood to be derived from topology in normal engine behavior:
  - bit `10` is set for a vertex iff the four cells meeting there are all fully wet
  - the engine recomputes that pattern from wet/dry topology rather than trusting the on-disk bit unconditionally
  - therefore `animation.bmp` should be treated mainly as a diagnostic/reference layer, not a reliable standalone authoring control
- `terrain/reflection.bmp` is now exported separately; on `85gy` it appears to be a superset of the wet area
- no terrain displacement OBJ is auto-imported unless `<folder>/displacement.obj` exists or `--obj` is passed explicitly
- `myth2_water_depth` now derives `water.bmp`-style media-type bands from terrain OBJ vs water OBJ depth
- the key fix in that generator was switching from one-depth-per-triangle to per-pixel interpolated depth classification inside each wet triangle
- for `85gy`, the current best threshold set is:
  - `160 500 840`
- good reference command:
  - `.\Release\myth2_water_depth.exe .\85gy .\85gy\displacement.obj .\85gy\85gy_water.obj 160 500 840`
- `--smooth` still exists there, but on `85gy` it does not visibly improve the result once per-pixel interpolation is in place
- Myth II OBJ orientation is now settled:
  - terrain OBJ geometry now matches the in-game / `terrain.bmp` orientation in Blender
  - `myth2_mesh` uses a horizontally flipped terrain UV convention so the textured playfield reads correctly in Blender
  - water OBJ geometry now matches the settled terrain OBJ world orientation
  - `myth2_water_mesh` keeps the water UV convention that makes `water.bmp` align correctly on the water surface
  - `myth2_mesh_import` matches the current terrain OBJ geometry convention
  - assembler-side terrain OBJ import matches `myth2_mesh_import`
  - assembler-side water OBJ import matches `myth2_water_mesh` so `media_height` round-trips remain consistent
- `myth2_assemble --edit` now also auto-detects `<folder>/<meshtag>_water.obj` and uses it to update `media_height` on wet cells only

Useful diagnostic commands:

```powershell
.\Release\myth2_mesh_diff.exe .\85gy .\85gy_plugin
.\Release\myth2_mesh_dump.exe .\85gy
.\Release\myth2_mesh_summary.exe .\85gy
```

Recommended next research step:

- compare original water regions against intentionally edited `water.bmp`, `animation.bmp`, and `reflection.bmp` regions
- remember that edited `animation.bmp` may be overwritten by the engine's topology-derived recompute of bit `10`
- focus on what additional state must change beyond safe wet/type flags and water OBJ media heights:
  - `media_height`
  - animation bit behavior
  - reflection bit behavior
  - shoreline / partial-water transition behavior

### Myth II mesh normal-table findings

Recent Ghidra work against `G:\Myth_2\Myth II.exe` identified the engine-side
mesh normal-table builder and the trig-table initializer.

Important functions:

- `FUN_004d95aa`
  - builds 1024-entry Q14 trig tables at runtime
  - seeds `DAT_006a9100` and `DAT_006a9900`
  - also fills `DAT_006a61c8` / companion lookup ranges used by `FUN_004d8e92`
- `FUN_004d8e92`
  - angle lookup helper
  - returns a 16-bit Myth angle from `(x, y)`-style inputs using the tangent tables
- `FUN_004d947e`
  - integer square root
- `FUN_00472237`
  - allocates and fills the 256-entry mesh normal table
  - allocation size is `0x1000`, implying `256` entries of `16` bytes each

The per-entry write pattern in `FUN_00472237` is now much clearer:

- `x = cos(az) * cos(pitch) >> 14`
- `y = sin(az) * cos(pitch) >> 14`
- `z = sin(pitch)`
- `yaw = FUN_004d8e92(x, y)`
- `pitch = FUN_004d8e92(z, isqrt(x*x + y*y))`

The raw instruction sequence confirming the pitch helper inputs is:

- `00472347 IMUL EAX,EAX`
- `0047234a IMUL ECX,EBP`
- `0047234d ADD EAX,ECX`
- `0047234f CALL 0x004d947e`
- `00472354 PUSH EAX`
- `00472355 MOVSX EAX,word ptr [ESI + 0x2]`
- `00472359 PUSH EAX`
- `0047235a CALL 0x004d8e92`

Current tooling status:

- `myth2_normal_table` reconstructs the runtime-built table from the current
  reverse-engineered port
- `myth2_normal_analyze` empirically buckets stored mesh normal-byte indices
  against geometric triangle normals from the extracted displacement mesh
- `myth2_normal_compare` compares the reconstructed runtime table against the
  empirical buckets and also tries nearest-neighbor matching

Current conclusion:

- the empirical buckets are real and many are very tight
- but the current reconstructed runtime table still does **not** line up with
  the stored mesh-byte indices well enough
- nearest-neighbor comparison shows many mesh buckets collapsing onto the same
  generated runtime entries, so this is not just a simple axis remap or
  permutation problem

Especially important observation:

- the currently reconstructed runtime table never reaches a horizontal ring
- measured range from `myth2_normal_table`:
  - `min_nz = 0.585815`
  - `max_nz = 1.0`

That means the reconstructed table only covers directions tilted up to about
`54` degrees from vertical.

This leaves two main possibilities:

1. the reconstruction of `FUN_00472237` is still missing some subtle detail
2. the stored Myth II mesh "normals" are intentionally clamped upward
   lighting/render normals rather than raw geometric face normals

Recommended next step from here:

- follow xrefs from the generated normal table pointer (`DAT_00638c14`) and
  determine where the runtime actually consumes the table
- specifically test whether the table is used for:
  - lighting / shading only
  - or collision / projectile bounce too

### Runtime normal consumer findings

Following xrefs from `DAT_00638c14` revealed a compact runtime access path:

- `FUN_004723fd(short triangle_select)`
  - given a mesh cell and a triangle selector, returns a pointer to that
    triangle's 16-byte normal-table entry
- `FUN_0047239c()`
  - determines which triangle of a mesh cell a point falls into
  - then calls `FUN_004723fd`
- `FUN_0049ab53(int object_index)`
  - calls `FUN_0047239c`
  - copies the returned normal entry into local stack variables
  - uses those values inside a broader movement/collision response routine

Most important new result:

- `FUN_004d9281` is the core vector-reflection helper

Decompiled form:

```cpp
void __fastcall FUN_004d9281(undefined4 param_1, short *normal, short *out)
{
    int dot_q14 =
        ((int)vin[1] * (int)normal[1] +
         (int)vin[2] * (int)normal[2] +
         (int)vin[0] * (int)normal[0]) >> 14;

    out[0] = vin[0] - (short)(normal[0] * dot_q14 >> 13);
    out[1] = vin[1] - (short)(normal[1] * dot_q14 >> 13);
    out[2] = vin[2] - (short)(normal[2] * dot_q14 >> 13);
}
```

This is the standard reflection form:

- `v' = v - 2 * (v · n) * n`

because the dot product is first reduced with `>> 14`, then multiplied by the
normal again with `>> 13`, effectively applying the factor of `2`.

Practical implication:

- Myth II really does use looked-up per-triangle mesh normals in a gameplay-side
  surface-response path
- this is not just a lighting-only normal-table system

Remaining open question:

- the reflection math is clearly real, but the current reconstructed table still
  looks much more upward-clamped than the empirical mesh-normal buckets
- so either:
  1. the table reconstruction is still missing a subtle detail, or
  2. the stored/used normals are intentionally clamped "response normals"
     rather than raw geometric face normals

### Empirical clamp sanity check

A quick check against the geometric-normal buckets from `myth2_normal_analyze`
does **not** support the simple "real cells never go below the reconstructed
upward clamp" hypothesis, at least not if the empirical geometric normals are
the right comparison target.

Using the empirical bucket centers from `85gy` and comparing the vertical
component (`avg_ny`, since the analyzer is `Y`-up) against the reconstructed
runtime-table minimum up component `0.585815`:

- weighted triangle samples below threshold: `38697 / 51200` (`75.58%`)
- weighted triangle samples at or above threshold: `12503 / 51200`
- bucket centers below threshold: `254 / 256`
- bucket centers at or above threshold: `2 / 256`

So:

- if the empirical geometric normals are the right comparison basis, the simple
  clamp hypothesis is **not** confirmed
- the mismatch remains real and large

This shifts the likely remaining reconstruction risk toward:

- `FUN_004d95aa` trig-table seeding details
- possible misinterpretation of which generated table is sine vs cosine in the
  normal-table builder
- or some other subtle data-interpretation issue before accepting the stronger
  "deliberately clamped response normal" explanation

### Correction: empirical analyzer had a unit-scale bug

The previous "clamp sanity check" conclusion was wrong because
`myth2_normal_analyze` and `myth2_normal_compare` were building geometric
triangle normals with inconsistent units:

- horizontal axes used `1.0` per cell
- vertical used raw `physical_height` values directly

But Myth II terrain heights are stored in fixed-point with
`WORLD_FRACTIONAL_BITS = 9`, so:

- `512` stored height units = `1` world-height unit

The analyzer/comparator therefore needed:

```cpp
physical_height * (1.0 / 512.0)
```

for the vertical coordinate when reconstructing geometric normals.

After fixing that scale bug:

- `myth2_normal_analyze` produces physically plausible geometric normals again
- example: index `194` now averages
  - `(-0.0055, 0.7016, -0.7125)`
  - with mean angular error `1.257` degrees
- `myth2_normal_compare` now matches the reconstructed runtime table very well

Corrected comparator result on `85gy`:

- best basis permutation:
  - `(+y,+z,+x)`
- weighted angular error:
  - `2.090` degrees
- max error among compared buckets:
  - `26.203` degrees

Many entries now match almost one-to-one, for example:

- index `0`
  - runtime `(0.000, 1.000, 0.000)`
  - empirical `(0.000, 1.000, 0.004)`
  - error `0.247` degrees
- index `2`
  - error `0.264` degrees
- index `43`
  - error `0.329` degrees
- index `182`
  - error `0.780` degrees

Nearest-neighbor matching also now behaves like a mostly correct table rather
than a collapsed many-to-one approximation.

Updated conclusion:

- the reconstructed runtime normal table is substantially correct
- the earlier large mismatch came from the analyzer/comparator unit-scale bug,
  not from a fundamental error in the `FUN_00472237` reconstruction
- Myth II's mesh normal-table system is now on solid ground:
  - runtime-generated 256-entry table
  - 8-bit per-triangle indices in the mesh
  - used in gameplay-side reflection/collision response

### Terrain import now regenerates packed normals

With the runtime normal table and basis mapping now validated, the terrain OBJ
import paths have been updated to regenerate the packed `normal` word from the
edited displacement mesh instead of preserving stale on-disk normals.

Updated code paths:

- `myth2_mesh_import`
- assembler-side `applyObjToMyth2Mesh` used by `myth2_assemble --edit`

Current regeneration rule:

1. reconstruct the two geometric triangle normals per cell from the edited
   displacement grid
2. scale vertical heights with `1 / 512`
3. convert from empirical OBJ basis into the validated runtime basis
4. choose the nearest of the 256 runtime normal-table entries
5. write those two 8-bit indices back into the cell's packed `normal` word

Practical result:

- edited displacement can now round-trip with corrected Myth II response normals
- projectile/collision reflection behavior should stay aligned with terrain edits

Cross-validated on `85gi` after the fix:

- best basis: `(+y, +z, +x)`
- weighted angular error: `2.148` degrees
- representative matches:
  - index `0`   err `0.138` deg
  - index `135` err `0.173` deg
  - index `71`  err `0.221` deg
  - index `16`  err `0.296` deg

### Normal-table entry layout

Each 16-byte entry in the table at `DAT_00638c14` is laid out as five
`int16` fields followed by 6 bytes of padding:

```text
offset  size  field
+0      2     x      (Q14 signed, normal X component)
+2      2     y      (Q14 signed, normal Y component)
+4      2     z      (Q14 signed, normal Z component)
+6      2     yaw    (16-bit Myth angle from x,y)
+8      2     pitch  (16-bit Myth angle from z,sqrt(x*x+y*y))
+10..15 6     padding
```

`Q14` here means signed fixed-point with 14 fractional bits, so `0x4000`
represents `1.0`. The yaw/pitch fields are precomputed by `FUN_004d8e92`
during table construction, presumably to avoid recomputing them per call
in the consumer paths.

### Basis-swap convention for future tooling

The runtime table is **Z-up** (`z = sin(pitch)` is the vertical component).
The current analyzer/comparator is **Y-up** (`vy` is vertical, derived from
`physical_height`). The empirically-confirmed mapping
`(engine_x, engine_y, engine_z) -> (analyzer_y, analyzer_z, analyzer_x)`
is the basis swap any future tool needs to apply when comparing the
runtime table against geometric normals computed in analyzer coordinates.

### Projectile-bounce pipeline (full picture)

Tying the normal-table work back to the original "what controls projectile
bouncing?" question, the complete decoded pipeline is:

Mesh side:

- `mesh_cell.normal` is a `word` packing two 8-bit indexes, one per triangle
- `FUN_0047239c` decides which of the cell's two triangles a contact point
  falls into
- `FUN_004723fd(triangle_select)` returns a pointer to that triangle's
  16-byte entry in the table at `DAT_00638c14`
- the entry yields the normal vector `(x, y, z)` plus precomputed yaw/pitch

Reflection math:

- `FUN_004d9281` applies the standard reflection
  - `v' = v - 2 * (v . n) * n`
  - implemented as `dot >> 14` then `* normal >> 13`
  - so the second multiplication implicitly applies the factor of `2`
- consumer site is the broader movement/collision response routine entered
  via `FUN_0049ab53`, which copies the returned normal entry into local
  stack variables before calling the reflector

Projectile-tag side (the per-projectile policy):

- whether a given projectile bounces vs sticks vs detonates is decided by
  flags in the `proj` tag, not by the mesh
- relevant flags include
  - `_projectile_detonates_at_rest_bit`
  - `_projectile_becomes_dormant_at_rest_bit`
  - `_projectile_contrail_frequency_reset_after_bouncing_bit`
- bounce sound and decal are also `proj`-tag references
  - `_projectile_sound_rebound`
  - `_projectile_sequence_bounce_stain`
  - `_projectile_anim_bounce_stain`

So the mesh contributes the contact normal and the proj tag decides the
post-collision behavior. There is no per-cell elasticity or restitution
field discovered yet; if any per-terrain damping exists it would be a
separate per-terrain-type table reached via `flags` bits 0..7.

### Myth II normal-regeneration round-trip work

Implemented normal regeneration in both terrain import paths:

- `myth2_mesh_import.cpp`
- `myth2_assemble.cpp`

The importer/assembler now:

- updates `physical_height` from `displacement.obj`
- recomputes two triangle normals per cell
- maps each triangle normal to the nearest entry in the validated
  256-entry runtime normal table
- writes the packed 16-bit normal word back into `mesh_cell.normal`

#### First round-trip result

Comparing original `85gy` against a plugin rebuilt from an edited
`displacement.obj` initially produced:

- `161` changed `physical_height` cells
- `8998` changed normal words

The key finding was that:

- `7294` of those normal changes were pure byte swaps
- **all** pure swaps were on even-parity cells (`((x ^ y) & 1) == 0`)

That isolated a triangle-slot ordering bug in the even-parity cell path.

#### Even-parity slot-order fix

Both import paths were patched so that after computing the natural
`A-B-C` / `A-C-D` triangle normals for even-parity cells, the two
triangle normals are swapped before packing into the 16-bit word.

Effect on the edited `85gy` test:

- before fix: `8998` normal words changed
- after fix:  `1706` normal words changed

So the major ordering bug was fixed.

#### Untouched control test

To separate "real edit effects" from baseline importer/exporter drift,
ran an untouched export/import control:

1. export `displacement.obj` from stock `85gy`
2. rebuild with `myth2_assemble --edit`
3. re-extract the plugin
4. compare `raw/mesh_tag.bin`

Results after the parity fix:

- `0` changed `physical_height` cells
- `1534` changed normal words

So most of the remaining drift was *not* from artist edits. It was
baseline stock-vs-regenerated normal mismatch.

#### Legacy/special-cell preservation

Inspection of those untouched-map mismatches showed that many occurred on
cells that appear to carry special or legacy-authored data patterns:

- `old normal word == 0`
- `is_not_rendered` bit set
- triangle type `13`
- dry cells carrying media-type nibbles (`0..3`)

Added a conservative preservation rule in both import paths:

- keep the original normal word unchanged on those special cells
- only regenerate normals on ordinary terrain cells

After that preservation pass, the untouched control improved to:

- `0` changed `physical_height` cells
- `416` changed normal words

#### Current edited round-trip state

Re-running the actual edited `85gy` round-trip with the parity fix and
preservation rules produced:

- `160` changed `physical_height` cells
- `421` changed normal words
- edited height bounds:
  - `x=95..111`
  - `y=86..100`

This is a major improvement over the original `8998` normal-word churn.

Interpretation:

- the big packed-normal ordering bug is fixed
- the user edit adds only a small number of extra normal changes above
  the untouched baseline (`421` edited vs `416` untouched)
- the remaining `416` untouched-map normal differences are likely due to
  residual stock-vs-regenerated quantization/selection mismatch, not
  write-order corruption

So the current stopping point is:

- terrain edit writeback is localized and stable
- only `physical_height` and `normal` change
- packed-normal regeneration is mostly right now
- the remaining work, if pursued, is to match Bungie's exact normal-index
  choice on some untouched stock slopes more closely

### Next pass: normal regeneration only on locally affected cells

The residual untouched-map normal drift turned out to be a practical
tooling issue rather than a field-layout issue:

- even after the parity fix, a stock export/import round-trip still
  regenerated normals across many untouched cells
- most of that was simply because the importer was recomputing normals
  for *every* cell, even when none of that cell's four corner vertices
  had changed in the imported `displacement.obj`

Implemented a locality rule in both import paths:

- reconstruct the original exported vertex grid from the current mesh
- compare it to the imported OBJ vertex grid
- only regenerate a cell's packed normal word if at least one of that
  cell's four corners (`A/B/C/D`) actually changed

This produced the clean result we wanted.

#### Untouched control after locality fix

Stock `85gy` export/import round-trip:

- `Applied OBJ displacement changes: 0`
- `Regenerated OBJ normal words: 0`

Binary comparison after re-extracting the rebuilt plugin:

- `0` changed `physical_height` cells
- `0` changed normal words

So the untouched round-trip is now exact again.

#### Edited `85gy` round-trip after locality fix

Using the user's edited `displacement.obj`:

- assembler reported:
  - `Applied OBJ displacement changes: 161`
  - `Regenerated OBJ normal words: 74`
- binary comparison after re-extracting the rebuilt plugin:
  - `160` changed `physical_height` cells
  - `66` changed normal words
  - edited height bounds:
    - `x=95..111`
    - `y=86..100`

This is the current best state:

- untouched export/import is byte-perfect again
- edited displacement changes remain localized
- normal regeneration is now local to geometry changes instead of
  perturbing stock normals across the map

## Oak Build schema notes

Inspected:

- `E:\Downloads\Oak-Build-126-769e41f-win\res\mesh.xml`
- `E:\Downloads\Oak-Build-126-769e41f-win\res\medi.xml`
- `E:\Downloads\Oak-Build-126-769e41f-win\res\proj.xml`

This build is worth keeping around as a reverse-engineering aid because it
ships human-readable XML schema files for many tag groups.

### `mesh.xml`

Confirms Oak still treats `mesh` as:

- a `1024`-byte header
- with trailing mesh/data payload

Useful confirmations for the mesh header:

- `landscape_collection_tag` (`.256`)
- `media_tag` (`medi`)
- `mesh_lighting_tag` (`meli`)
- `connector_tag` (`conn`)
- `particle_system_tag` (`part`)
- `map_description_string_list_tag` (`stli`)
- `pregame_collection_tag` / `overhead_map_collection_tag` / `postgame_collection_tag`
- `wind_tag`
- `fog_color`, `fog_density`
- `reverb_environment`, `reverb_volume`, `reverb_decay_time`, `reverb_damping`

Useful Oak-era header deltas vs our current Myth II mental model:

- two explicit next-mesh fields:
  - `next_mesh_success`
  - `next_mesh_failure`
- `plugin_name` (`char[32]`)
- `extra_flags` (`ulong`)
- explicit success/failure postgame narration fields:
  - collection tags
  - storyline tags
  - caption tags
  - sound tags
- `minimum_zoom_factor`
- `team_names_override_string_list_tag`

So Oak confirms the general `mesh` header lineage strongly, but also shows
later-era header growth in semantically meaningful named fields.

### `medi.xml`

This is especially useful because it directly confirms the smaller,
practical Myth-II-era `medi` layout we care about:

- `flags`
- `collection_reference_tag` (`core`)
- `projectile_group_tags[16]`
- `reflection_tint_fraction`
- `reflection_tint_color`
- `surface_effect_density`
- `surface_effect_local_projectile_group_tag`
- `wobble_magnitude_i/j/k`
- `wobble_phase_multiplier_i/j/k`
- `effects_per_cell`
- `time_between_building_effects`
- `reflection_transparency`

Directly useful confirmation:

- Oak labels `flags:0` as **`Media Does Not Reflect`**

That lines up with the Vengeance/Fear-lineage interpretation we were already
using and strengthens confidence in our `medi` dumper work.

Notable omission compared with the older Vengeance source headers:

- Oak's XML does **not** expose fields like:
  - `emboss_fraction`
  - `min_opacity`
  - `max_opacity`
  - `max_opacity_depth`
  - `spec_min`
  - `spec_max`
  - layered `texdata`

Possible interpretations:

- Oak's editor schema intentionally hides/omits rarely used trailing fields
- Oak's target engine/tagset simplified or repurposed part of the older
  media structure
- our earlier `wate` binary dump still remains the stronger source for the
  full stock Myth II field set

So: Oak strongly confirms the front/core `medi` fields, but should not yet
be treated as proof that the older trailing fields vanished from Myth II.

### `proj.xml`

This is also very useful because it cleanly names several projectile-side
collision/bounce fields we had been inferring from code:

- `splash_or_rebound_effect_type`
- `detonation_projectile_group_tag`
- `contrail_projectile_tag`
- `inertia_lower_bound`
- `inertia_delta`
- `random_initial_velocity`
- `detonation_frequency`
- `media_detonation_frequency`
- `detonation_velocity`
- `guided_turning_speed`
- `maximum_safe_acceleration`
- `acceleration_detonation_fraction`
- `local_projectile_group_tag`

Particularly helpful UI/flag labels from Oak:

- `flags:5` = `At Rest`
- `flags:10` = `Frequency Resets After Bouncing`
- `flags:17` = `Remains After Detonation`
- `flags:6` = `Affected By Wind`
- `flags:14` = `Cannot Be Accelerated`
- `flags:13` = `Melee Attack`
- `sounds[1]` is explicitly the `Rebound Tag`
- sequence slot `2` is explicitly `Bounce`

This reinforces the current conclusion from the Myth II binary work:

- mesh normals provide the contact/reflection direction
- projectile tags provide the policy and effect behavior around bouncing,
  detonation, rebound effects, and media interactions

### Practical value of Oak for future work

Oak appears useful in two different ways:

1. Schema/reference value
- the XML files give named field definitions cheaply
- great for cross-checking struct layouts and UI semantics

2. Binary behavior value
- the shipped exe is still worth Ghidra work for:
  - runtime recomputation rules
  - editor-side mesh processing behavior
  - exact normal/index quantization behavior if Oak exposes it

Immediate takeaway:

- Oak is worth mining first through its XML schemas
- Ghidra should be the second pass, reserved for behavior questions the
  schemas do not answer

### Oak exe behavior pass

We then ran a first focused headless Ghidra pass on:

- `E:\Downloads\Oak-Build-126-769e41f-win\Oak-Build-126-769e41f-x64.exe`

using local scripts in:

- `extractor/ghidra_scripts/`

Important string/xref anchors found:

- `C:\magma\Oak\MeshEdit.cpp`
- `Vertex media`
- `Vertex media wobble`
- `Terrain Type`
- `Toggle Media Animation`
- `Mesh Dimensions: ... Media Animation: %s ...`

#### `MeshEdit.cpp` helper

`FUN_14012a880` is a clear mesh-edit helper from `MeshEdit.cpp`.

What it does:

- allocates a rectangular buffer
- copies a sub-rectangle out of a source mesh-backed array
- enforces bounds assertions like:
  - `sx + width <= sw`
  - `sy + height <= sh`

This strongly suggests Oak internally manipulates mesh layers through
typed 2D buffer extractions rather than only through ad hoc per-cell edits.

#### `Vertex media` and `Vertex media wobble`

`FUN_1400d4ed0` appears to build per-tool/per-layer descriptors.

Confirmed named descriptor cases include:

- `Vertex deform`
- `Vertex media`
- `Vertex media wobble`

This is a useful semantic confirmation that Oak treats:

- displacement/deformation
- media assignment
- media wobble/animation-related state

as distinct editable concepts.

#### Terrain types dialog

`FUN_140128710` constructs a `TerrainTypesDialog`.

Useful concrete evidence from the decompile:

- dialog title is `Terrain Type`
- it includes `Detail Texture`
- it includes `Automatic Detail Texturing`
- it explicitly populates media entries:
  - `dwarf depth media`
  - `human depth media`
  - `giant depth media`
  - `deeper than giant depth media`
- one call passes `0x77617465`, i.e. tag `wate`

This is strong independent confirmation that Oak still understands the
same 4 media-depth classes we use in Myth II.

#### Mesh/detail menu handler

`FUN_140133220` is a menu/command handler for the mesh/detail tool UI.

Useful cases:

- case `2`
  - `FUN_14012cd50(param_1);`
  - `FUN_14012cd50` sets `*(param_1 + 0x3a68) = 1`
  - then loads `res/dtex.act`
  - then refreshes dependent editor state
  - interpretation:
    - this is the `New Detail Map (Blank)` style path that enables
      detail-map editing mode

- case `0x11`
  - toggles `*(param_1 + 0x3a7c)` between `0` and `1`
  - this is wired directly to menu text `Toggle Media Animation`

Corrected interpretation:

- this is best understood as an Oak 3D viewer / preview toggle
- it controls whether animated media motion is shown in the editor viewport
- it should **not** be treated as evidence of a directly stored mesh flag
  by itself

So the useful split is:

- `Toggle Media Animation`
  - viewer/editor preview state
- `Vertex media wobble`
  - still a meaningful named editing concept that may correspond to stored
    data or derived mesh/media semantics

Updated takeaway:

- Oak distinguishes live media animation preview from media-related editing
  concepts
- the toggle itself is not evidence that a shipped Oak/Myth mesh stores a
  simple `animation on/off` bit in the same way

#### Oak `vertex detail` / passability image behavior

We added diagnostic exports in `myth2_extract`:

- `terrain/passability_tri0.bmp`
- `terrain/passability_tri1.bmp`

and compared them visually against Oak's exported image:

- `E:\myth\85 gimble.bmp`

Findings:

- Oak's image is **not** a faithful per-triangle export like our full
  `passability.bmp`
- it aligns primarily with the `tri0` version
- diagonal mixed-cell edges line up with `passability_tri0.bmp`, which
  strongly suggests Oak collapses each cell to a single representative
  terrain type derived from triangle 0

Important refinement:

- Oak does **not** appear to be a strict raw `tri0` dump
- a few isolated black single cells between flagged regions are filled in by
  Oak where our raw `tri0` export leaves them empty

Best current interpretation:

- Oak `vertex detail` is a lossy, simplified passability surface
- it is mostly `tri0`-derived
- with some small neighborhood cleanup / hole-filling behavior applied

Implication:

- round-tripping through Oak's image would likely flatten mixed cells and
  may also normalize tiny isolated gaps

#### Oak 3DMF reconnaissance

We did a focused Oak pass to judge whether adding `3DMF` export alongside
`OBJ` is worthwhile and what flavor Oak likely expects.

Important strings from the Oak exe:

- `x3DMFParser::parse3DMetaFile`
- `x3DMFParser::parseTriMesh`
- `x3DMFParser::parseAttributeArray`
- `x3DMFParser::parsePixmapTexture`
- `C:\magma\Oak\3DMFModel.cpp`
- `Open 3DMF file`
- `Convert 3DMF to LWO`
- `Export LWO...`

High-confidence conclusions:

- Oak definitely **imports** `3DMF`
- Oak definitely **exports** `LWO`
- Oak's `3DMF` import path is real editor code, not dead strings

Useful behavior clue from `x3DMFParser::parseTriMesh`:

- the parser expects a `TriMesh` object
- it reads a vertex count and triangle count
- it allocates vertex and triangle arrays
- it reads vertices as triples of values
- after reading each vertex, it swaps the 2nd and 3rd components
  (`y`/`z` style axis remap)
- it reads triangle index triples
- it then parses additional trailing fields/tokens, including a required
  `True` / `False` token

Best current interpretation:

- Oak likely expects a fairly standard text `3DMF` TriMesh-based model,
  not some completely proprietary geometry blob
- Oak's parser also knows about:
  - attribute arrays
  - pixmap textures

Practical export takeaway:

- supporting `3DMF` export in our tools looks worthwhile
- the first target should probably be:
  - a plain text `3DMF` TriMesh
  - with points, triangle indices, and texture support if feasible
- Oak may not require us to emit every advanced feature on the first pass,
  but we should assume:
  - axis remap matters
  - texture-related objects may matter for a polished result

#### First-pass Myth II 3DMF export

Implemented a first-pass `3DMF` terrain export in:

- `myth2_mesh.cpp`

Behavior:

- `myth2_mesh` now dispatches by output extension:
  - `.obj` => existing Wavefront OBJ export
  - `.3dmf` / `.3df` => ASCII `3DMF` export

Current `3DMF` writer characteristics:

- emits a text `3DMetafile ( 1 6 Normal toc> )`
- uses shared-vertex `Mesh` geometry
- writes:
  - vertex list
  - triangle faces derived from the Myth II alternating cell diagonals
  - `0` contours
  - a simple `AttributeSet` container with white `DiffuseColor`

It does **not** yet emit:

- `TriMesh`
- texture UVs / pixmap textures
- normals / attribute arrays
- water-surface `3DMF`

So this is an intentional first interoperability pass:

- useful for Oak/QuickDraw-3D-style ingest experiments
- not yet a fully featured textured `3DMF` path

Generated test file:

- `build/85gy/displacement.3dmf`

#### First-pass Myth II LWO2 export

Oak crashed on the first-pass `3DMF` import, so the next interchange target
shifted to `LWO`, which Oak appears to favor more directly.

Supporting clues from the Oak executable:

- strings include:
  - `LightWave Object`
  - `Export LWO...`
  - `Convert 3DMF to LWO`
  - `*.lwo`
  - `.lwo`
  - `LWO creation failed.`
- there is also an `LWO2` signature in the binary strings, which strongly
  suggests Oak understands modern LightWave object files rather than only the
  old `LWOB` variant.

Implemented a first-pass binary `LWO2` terrain export in:

- `myth2_mesh.cpp`

Behavior:

- `myth2_mesh` now dispatches by output extension:
  - `.obj` => existing Wavefront OBJ export
  - `.3dmf` / `.3df` => existing ASCII `3DMF` export
  - `.lwo` => new binary `LWO2` export

Current `LWO2` writer characteristics:

- emits a standard `FORM ... LWO2` container
- writes:
  - `TAGS` with a single `terrain` surface
  - `LAYR`
  - `PNTS`
  - `POLS` of type `FACE`
  - `PTAG` binding every polygon to the `terrain` surface
  - `VMAP` `TXUV` with per-vertex UVs
  - `SURF` with a simple white diffuse surface
- uses the same Myth II alternating cell diagonals and `1/512` default height
  scaling as the OBJ export

This is intentionally a minimal Oak-ingest/interchange pass:

- terrain only
- no water-surface `LWO`
- no texture clip/image block wiring yet
- no richer surface/material graph yet

Generated test file:

- `build/85gy/displacement.lwo`

#### Retired 3DMF export

The experimental `3DMF` terrain export in `myth2_mesh` was removed after
testing. Oak crashed on import, and the format no longer looks worth pursuing
for this workflow. The active interchange targets are now:

- `OBJ` for Blender/general editing
- `LWO2` for Oak/LightWave-style interchange

#### Oak 3DMF second pass

After `LWO2` and `LWOB` both crashed Oak as well, the `3DMF` path was restored
as the more diagnosable interchange experiment. The new working hypothesis is
that Oak's `3DMF` parser wants a real `TriMesh` object, not the earlier
shared-vertex `Mesh` export.

Updated `myth2_mesh.cpp` so `.3dmf` / `.3df` now write:

- `3DMetafile ( 1 6 Normal toc> )`
- `Container`
- `TriMesh`
- vertex count
- raw vertex triples
- triangle count
- triangle index triples
- trailing `False`

Notes:

- Oak's parser was previously observed to swap the 2nd and 3rd vertex
  components after reading each vertex, so this second pass emits coordinates
  in `(x, z, y)` order to compensate.
- The `.lwo` export path was removed again from the active tool interface,
  since both `LWO2` and `LWOB` variants caused Oak to crash outright.

#### Oak interchange shelved

After several more passes, Oak interchange was intentionally shelved again.
Both Oak and a generic online 3DMF viewer rejected the generated files, so the
remaining problem is not just Oak being picky; our experimental `3DMF` writer
was still not producing a broadly valid enough file to keep justifying more
blind iteration.

We also learned several useful things from reverse engineering Oak:

- `parseTriMesh` reads:
  - integer triple array first
  - float triple array second
  - six trailing floats
  - `True` or `False`
- the integer triples are triangle indices, and Oak swaps the 2nd and 3rd
  values of each triple
- `parseAttributeArray` supports a per-vertex UV array
- `parsePixmapTexture` supports at least `ARGB32` and `RGB16`

Even with `TriMesh`, `AttributeArray`, and `PixmapTexture` added, the files
were still rejected. The stable outcome is:

- keep `OBJ` as the only supported terrain interchange export for now
- revisit `3DMF` only if we obtain a known-good sample file to diff against

## Source tree reorganization

The C++ source files were split by game lineage:

- `myth2/`
  - all `myth2_*` tools
  - shared Myth II header `myth2_mesh_flags.h`
- `tfl/`
  - TFL-era `myth_*` tools
  - exploratory helpers `gor_dump.cpp`, `grid_dump.cpp`, and `shadow_check.cpp`

`CMakeLists.txt` was updated so executable target names are unchanged; only the
source paths changed. The README quick-compile examples and relevant doc links
were updated to the new paths.

Verification:

- `cmake -S . -B build`
- full Release build passed after setting `TEMP`/`TMP` to `build/tmp` to avoid
  unrelated MSBuild temp-file permission errors under `E:\Temp`
