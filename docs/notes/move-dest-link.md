# A move's destination, judged where it leads

Move to folder keeps frames in the library: the destination must be
inside a library root, and never inside an archive root. The check
took the destination as written, and accepted it when either the
written path or the resolved path started with a root. A link inside
a root, say `lib/out` leading to a folder outside every root, passed
on its written path, and the frames moved out of the library to
wherever the link led.

**The destination is resolved first**, and only the resolved path is
compared, against each root resolved the same way. A link inside a
root is judged by the folder it leads to: into the library or another
root it is allowed, out of the library it is refused as any outside
folder is, and into an archive it is refused as the archive is.

**A destination that cannot be resolved is refused**, with the reason
in the log, rather than judged on its written path. Nothing is lost by
it: the move does not make a missing destination, so a folder that is
not there could not take the frames anyway. A folder that went offline
is caught before this, by the offline check.

**Roots are resolved at the check, not trusted as stored.** A root
added in the window is stored resolved already, so a root that is a
link to an external drive is stored as the drive's folder, and a
destination on that drive resolves to the same place. A roots file
written by hand, or a run that names its roots on the command line,
keeps them as given; resolving them at the check makes the two sides
compare alike either way. A root that cannot be resolved matches no
resolved destination, so it allows nothing.

**The archive check takes the same resolved path.** A link inside a
root that leads into an archive was refused already, since its
resolved path matched the archive's, and it still is. What changes is
the other way round: a link inside an archive that leads into the
library is judged by the library folder the frames land in, as every
other destination is.
