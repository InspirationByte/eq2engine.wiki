Script reference

```
// output model filename
modelfilename		"models/cityobjs/example_dumpster.egf";

source_path		"<ESM and OBJ files path>";

// add material paths
materialpath		"";
materialpath		"models/cityobjs/";

// these keys terminates any materials
notextures;
nomaterials;

// these keys determines material groups (AKA skins)
materialgroup		"material1" "material2";

global_scale		X Y Z;
global_offset		X Y Z;

// define models
model			"<model name>" "<ESM or OBJ filename>";

// if you want to apply shape key to the model
model			"<model name>" "<filename>" shapeby "<ESX filename>";

// you can merge multiple models into one
// but shapes not supported by this way
model "<model name>"
{
	"<filename>";
}

// you can add multiple sections of lods
lod <distance>
{
	replace "<model name>"		"<ESM or OBJ filename>"
	// replace ...
}

// adds motion package
addmotionpackage	"<package filename>";

// bodygroup def
bodygroup 		"<body group name>" "model name";

// adding an attachment to bone
attachment "<name>" "<bone name>" PosX PosY PosZ AngleX AngleY AngleZ;

// defining an IK chain
ikchain "<chain name>" "<effector bone>"
{
	damping		<bone name> <value>;
	// ..

	link_limits	"<bone name>" MinX MinY MinZ MaxX MaxY MaxZ;
}

// define physics objects.
// there can be multiple
physics "body"
{
	model		<EGF, OBJ filename or defined model>;
	mass		"900";		// set to zero if you want static
	surfaceprops	"dumpster";
	
	dont_simplify	<0/1>;	// Disables simplification. Bullet convex mesh generator can fuck up sometimes
	
	groupdivision	<0/1>;	// Used to generate concave models and ragdolls. Enabled by default for ragdolls.
	compound	<0/1>;	// When groupdivision enabled it makes physics model as single object. Otherwise it creates multiple objects
	concave		<0/1>	// Grouped objects
	
	// ragdoll bone limits
	bones
	{
		"Hip.l"
		{
			x_axis		limit -120 0;
			y_axis 		limit -10 10;
			z_axis 		limit -20 20;
			mass		1;

			bodypart	4;		// because ragdolls are used as hitboxes, we can define damage body part
		};
	};
};
```