name: Animated GitHub Analytics

on:
  workflow_dispatch:
  schedule:
    - cron: '17 2 * * *'

permissions:
  contents: write

concurrency:
  group: animated-analytics
  cancel-in-progress: false

jobs:
  generate:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Fetch cards and add animated glow
        shell: bash
        run: |
          python - <<'PY'
          import pathlib
          import urllib.request
          import urllib.parse
          import xml.etree.ElementTree as ET
          import re
          import time

          NS = 'http://www.w3.org/2000/svg'
          ET.register_namespace('', NS)
          ET.register_namespace('xlink', 'http://www.w3.org/1999/xlink')

          def tag(n):
              return '{' + NS + '}' + n

          user = 'mahmoud-sayed404'

          common = dict(
              theme='tokyonight',
              hide_border='true',
              border_radius='15',
              bg_color='00000000'
          )

          cards = {
              'stats': (
                  'https://github-readme-stats.vercel.app/api',
                  dict(username=user, show_icons='true',
                       disable_animations='true')
              ),
              'languages': (
                  'https://github-readme-stats.vercel.app/api/top-langs/',
                  dict(username=user, layout='compact',
                       disable_animations='true')
              ),
              'streak': (
                  'https://streak-stats.demolab.com/',
                  dict(user=user)
              ),
          }

          out = pathlib.Path('assets/analytics')
          out.mkdir(parents=True, exist_ok=True)

          def generate(name, endpoint, params):

              url = endpoint + '?' + urllib.parse.urlencode(common | params)

              req = urllib.request.Request(
                  url,
                  headers={'User-Agent': 'GitHub Analytics Workflow'}
              )

              with urllib.request.urlopen(req, timeout=45) as r:
                  original = ET.fromstring(r.read())

              if original.tag != tag('svg'):
                  raise ValueError('Not an SVG')

              content = ' '.join(original.itertext()).lower()

              if any(x in content for x in (
                  'something went wrong',
                  'rate limit',
                  'could not fetch',
                  'error fetching',
                  'maximum retries'
              )):
                  raise ValueError('Provider returned an error card')

              vb = original.get('viewBox')

              if vb:
                  x, y, w, h = map(float, re.split(r'[ ,]+', vb.strip()))
              else:
                  x = y = 0
                  w, h = [
                      float(re.match(r'[0-9.]+', original.get(k)).group())
                      for k in ('width', 'height')
                  ]

              if w <= 0 or h <= 0:
                  raise ValueError('Invalid dimensions')

              pad = 15

              root = ET.Element(tag('svg'), {
                  'width': str(w + 2 * pad),
                  'height': str(h + 2 * pad),
                  'viewBox': f'0 0 {w + 2 * pad} {h + 2 * pad}'
              })

              defs = ET.SubElement(root, tag('defs'))

              # Gradient background
              gradient = ET.SubElement(defs, tag('linearGradient'), {
                  'id': 'analytics-bg',
                  'x1': '0%',
                  'y1': '0%',
                  'x2': '100%',
                  'y2': '100%'
              })

              ET.SubElement(gradient, tag('stop'), {
                  'offset': '0%',
                  'stop-color': '#253453'
              })

              ET.SubElement(gradient, tag('stop'), {
                  'offset': '100%',
                  'stop-color': '#111322'
              })

              # Rounded corners
              clip = ET.SubElement(defs, tag('clipPath'), {
                  'id': 'analytics-rounded'
              })

              ET.SubElement(clip, tag('rect'), {
                  'x': str(pad),
                  'y': str(pad),
                  'width': str(w),
                  'height': str(h),
                  'rx': '18'
              })

              phase = {
                  'stats': '0s',
                  'languages': '-1.6s',
                  'streak': '-3.2s'
              }[name]

              # Animated outer glow
              for i in range(5, 0, -1):

                  glow = ET.SubElement(root, tag('rect'), {
                      'x': str(pad),
                      'y': str(pad),
                      'width': str(w),
                      'height': str(h),
                      'rx': '18',
                      'fill': 'none',
                      'stroke': '#70a5eb',
                      'stroke-width': str(i * 4),
                      'opacity': '.035'
                  })

                  ET.SubElement(glow, tag('animate'), {
                      'attributeName': 'opacity',
                      'values': f'0.025;{0.11 if i > 1 else 0.32};0.025',
                      'dur': '5s',
                      'begin': phase,
                      'repeatCount': 'indefinite'
                  })

              group = ET.SubElement(root, tag('g'), {
                  'clip-path': 'url(#analytics-rounded)'
              })

              ET.SubElement(group, tag('rect'), {
                  'x': str(pad),
                  'y': str(pad),
                  'width': str(w),
                  'height': str(h),
                  'rx': '18',
                  'fill': 'url(#analytics-bg)'
              })

              original.set('x', str(pad))
              original.set('y', str(pad))
              original.set('width', str(w))
              original.set('height', str(h))
              original.set('viewBox', f'{x} {y} {w} {h}')

              # Glass lighting effect
              shine = ET.SubElement(defs, tag('radialGradient'), {
                  'id': 'analytics-shine',
                  'cx': '10%',
                  'cy': '0%',
                  'r': '85%'
              })

              ET.SubElement(shine, tag('stop'), {
                  'offset': '0%',
                  'stop-color': '#7aa2f7',
                  'stop-opacity': '.14'
              })

              ET.SubElement(shine, tag('stop'), {
                  'offset': '100%',
                  'stop-color': '#bb9af7',
                  'stop-opacity': '0'
              })

              ET.SubElement(group, tag('rect'), {
                  'x': str(pad),
                  'y': str(pad),
                  'width': str(w),
                  'height': str(h),
                  'fill': 'url(#analytics-shine)'
              })

              group.append(original)

              # Animated blue and purple border
              edge = ET.SubElement(root, tag('rect'), {
                  'x': str(pad + .5),
                  'y': str(pad + .5),
                  'width': str(w - 1),
                  'height': str(h - 1),
                  'rx': '18',
                  'fill': 'none',
                  'stroke': '#70a5eb',
                  'opacity': '.25'
              })

              ET.SubElement(edge, tag('animate'), {
                  'attributeName': 'opacity',
                  'values': '.2;.8;.2',
                  'dur': '5s',
                  'begin': phase,
                  'repeatCount': 'indefinite'
              })

              ET.SubElement(edge, tag('animate'), {
                  'attributeName': 'stroke',
                  'values': '#70a5eb;#bb9af7;#70a5eb',
                  'dur': '5s',
                  'begin': phase,
                  'repeatCount': 'indefinite'
              })

              return ET.tostring(
                  root,
                  encoding='utf-8',
                  xml_declaration=True
              )

          # Generate all analytics cards
          for name, (endpoint, params) in cards.items():

              for attempt in range(3):

                  try:
                      result = generate(name, endpoint, params)
                      (out / (name + '.svg')).write_bytes(result)
                      break

                  except Exception as e:
                      print(f'{name}: attempt {attempt + 1}: {e}')

                      if attempt == 2:
                          raise

                      time.sleep(10 * (attempt + 1))

          PY

      - name: Commit updated cards
        run: |
          git config user.name 'github-actions[bot]'
          git config user.email '41898282+github-actions[bot]@users.noreply.github.com'

          git add assets/analytics

          if git diff --cached --quiet; then
            exit 0
          fi

          git commit -m 'Update animated analytics cards'
          git pull --rebase origin main
          git push origin HEAD:main
