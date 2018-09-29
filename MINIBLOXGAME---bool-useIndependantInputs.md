located in
MINIBLOXGAME.cs (MINIBLOXGAME9, INPUT5, PG9)

bool useIndependantInputs = false
on every frame it calls ByteKeyUpdate()

bool useIndependantInputs = true
on every frame it calls keyMethod()

PLEASE OVERRIDE keyMethod() WHEN UII = 1 OR ELSE NO INPUTS CAN BE RECEIVED!

An example of how to use useIndependantInputs = true

```cs
namespace Miniblox
{
    public class TestGame : MINIBLOXGAME
    {
        public TestGame(int width, int height, string title) : base(width, height, title, Color4.BlueViolet, true)
        {
            
        }

        // overrides

        protected override void MiniClose(EventArgs e = null)
        {
            base.MiniClose(e);
        }
        protected override void MiniRender(FrameEventArgs e = null)
        {
            base.MiniRender(e);
        }
        protected override void MiniInitialize(EventArgs e = null)
        {
            base.MiniInitialize(e);
        }
        protected override byte[] MiniUpdate(byte[] cKeys, FrameEventArgs e = null)
        {
            return base.MiniUpdate(cKeys,e);
        }
        protected override byte[] KeyMethod(byte[] cKeys)
        {
            byte[] byteKeys = Input.ByteKeyUpdate();

            MiniUpdate(byteKeys);

            return base.KeyMethod(cKeys);
        }
    }
}
```
