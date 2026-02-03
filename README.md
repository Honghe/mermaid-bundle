# Mermaid.js Custom Bundle (with ELK Layout)

This project bundles **Mermaid.js** and the **ELK Layout engine** into a single, high-performance JavaScript file. It is optimized for modern browsers and headless environments likee **Python Playwright**.

# Quick Start

## 1. Build the Bundle

Ensure you have Node.js installed, then run:

```bash
# Install dependencies
npm install mermaid @mermaid-js/layout-elk esbuild

# Run the build command
npx esbuild index.js --bundle --minify --format=iife --target=es2024 --outfile=mermaid.bundle.js
```

Use code with caution.

## 2. Integration with Playwright (Python)

The `iife` format allows you to inject Mermaid directly into the browser context.

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    page = p.chromium.launch().new_page()
    
    # Inject the local bundle (No internet required)
    page.add_script_tag(path="mermaid.bundle.js")
    
    # Render a chart using ELK layout
    chart_definition = """
    graph TD
      A --> B
    """
    
    result = page.evaluate(f"""
        async () => {{
            mermaid.initialize({{ startOnLoad: false }});
            const {{ svg }} = await mermaid.render('id1', `{chart_definition}`);
            return svg;
        }}
    """)
    print(result)
```

Or

```python
# Get the absolute path to your local bundle
bundle_path = Path("mermaid.bundle.js").absolute().as_uri()

html_template = """
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <!-- Load the IIFE bundle locally -->
    <script src="{bundle_url}"></script>
    <script>
        // No need to import, mermaid is already on window
        mermaid.initialize({{ 
            startOnLoad: true,
            theme: '{theme}',
            securityLevel: 'loose',
            {flowchart_config}
        }});
    </script>
    <style>
        /* ... your styles ... */
    </style>
</head>
<body>
    <div class="mermaid" id="diagram">
{mermaid_code}
    </div>
</body>
</html>
"""

html_content = html_template.format(
    bundle_url=bundle_path, # Pass the local file URL here
    theme=theme,
    background_color=background_color,
    mermaid_code=mermaid_code,
    flowchart_config=flowchart_config,
)
```

Use code with caution.

# Project Structure

- **`index.js`**: The entry point. It imports `mermaid`, registers `elkLayouts`, and attaches the instance to `window.mermaid` for global access, and export as default.
- **`mermaid.bundle.js`**: The generated production file. Contains all logic for D3, Dagre, and ELK.
- **`package.json`**: Manages versions of Mermaid and ELK to ensure build reproducibility.

# Configuration Details

| Feature | Setting | Reason |
| :--------------- | :------- | :----------------------------------------------------------- |
| **Format** | `iife` | Allows direct access via `window.mermaid` in Playwright. |
| **Target** | `es2024` | Uses modern JS features for smaller size and faster execution. |
| **Engine** | `ELK` | Included via `mermaid.registerLayoutLoaders` for complex diagrams. |
| **Minification** | Enabled | Reduces file size from ~5MB to ~1.5MB. |

# Maintenance Notes

- **Updating Mermaid**: Run `npm update mermaid` and rebuild the bundle to get the latest features.

- **ELK Usage**: To trigger ELK in your charts, ensure your Mermaid code starts with the directive:

  mermaid

  ```
  ---
  config:
    layout: elk
  ---
  graph TD...
  ```

  Use code with caution.
