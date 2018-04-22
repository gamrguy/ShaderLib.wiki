# Getting Started with ShaderLib

In order to start using ShaderLib, you have to tell ShaderLib to get things ready for you.  
To do so, simply add this line to your Mod's Load function:
```cs
ShaderLib.ShaderLoader.RegisterMod(this);
```
That's it! Now you will be able to create `GlobalShader` and `ModArmorShaderData` classes, which ShaderLib will autoload for you (or not, if desired).