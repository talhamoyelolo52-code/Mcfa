# MC Plugin Compiler Pro v3.2 (WRAPPER FIX)

## Fixed in v3.2
- Gradle wrapper validation (checks jar size)
- Fallback to system gradle if wrapper missing/corrupted
- GRADLE_OPTS daemon disabled in Dockerfile
- Better error messages for wrapper issues

## Pages
- Home `/` - Landing with stats, features, recent builds
- Compiler `/compiler` - Upload, compile, logs, history
- Detail `/detail/:id` - Build info, download, colored logs

## Deploy
```bash
unzip minecraft-plugin-compiler-v3.2-wrapper-fix.zip
cd minecraft-plugin-compiler
npm install
railway login
railway init
railway up
```