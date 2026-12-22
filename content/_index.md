---
# Leave the homepage title empty to use the site title
title: ''
summary: ''
date: 2022-10-24
type: landing

sections:
  - block: resume-biography-3
    content:
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: me
      text: ''
      # Show a call-to-action button under your biography? (optional)
      button:
        text: Download CV
        url: uploads/resume.pdf
      headings:
        about: 'About Me'
        education: ''
        interests: ''
    design:
      biography:
        style: 'text-align: justify; hyphens: auto;'
      # Use the new Gradient Mesh which automatically adapts to the selected theme colors
      background:
        gradient_mesh:
          enable: true

      # Name heading sizing to accommodate long or short names
      name:
        size: md # Options: xs, sm, md, lg (default), xl

      # Avatar customization
      avatar:
        size: medium # Options: small (150px), medium (200px, default), large (320px), xl (400px), xxl (500px)
        shape: circle # Options: circle (default), square, rounded
  - block: markdown
    content:
      title: '📚 Research Area'
      subtitle: ''
      text: |-
        My current research focuses on non-stationarity in reinforcement learning (RL). Markov decision processes typically assume that the environment's dynamics and rewards stay fixed over time, but real-world settings often violate this assumption. For instance, traffic patterns shift after a road closure and wind changes how a drone responds to the same command. I explore how to make RL algorithms robust to such changes.

        My prior work applied machine learning and optimization to energy systems and robotics, with the goal of building data-driven methods that hold up in the real world. I developed models for electrical load forecasting, energy prediction in commercial buildings, and detection of false data injection attacks in smart grids. I also explored how vision-language models can guide drones using a single camera and no map. More recently, I studied risk-aware hosting capacity for connecting flexible loads to distribution networks.

        ***If your interests overlap with mine, please reach out. I'm always happy to collaborate.***

    design:
      columns: '1'
      css_class: my-research
  - block: collection
    id: papers
    content:
      title: Featured Publications
      filters:
        folders:
          - publications
        featured_only: true
    design:
      view: article-grid
      columns: 2
  - block: markdown
    content:
      title: Recent Publications
      text: ''
    design:
      spacing:
        padding: ['4rem', 0, 0, 0]
  - block: collection
    content:
      title: '<span class="text-xl">Preprints</span>'
      count: 0
      filters:
        folders:
          - publications
        publication_type: article
    design:
      view: citation
      spacing:
        padding: ['1rem', 0, '1rem', 0]
  - block: collection
    content:
      title: '<span class="text-xl">Conference Papers</span>'
      count: 0
      filters:
        folders:
          - publications
        publication_type: paper-conference
    design:
      view: citation
      spacing:
        padding: ['1rem', 0, '1rem', 0]
  - block: collection
    content:
      title: '<span class="text-xl">Journal Articles</span>'
      count: 0
      filters:
        folders:
          - publications
        publication_type: article-journal
    design:
      view: citation
      spacing:
        padding: ['1rem', 0, '1rem', 0]
  # - block: collection
  #   id: talks
  #   content:
  #     title: Recent & Upcoming Talks
  #     filters:
  #       folders:
  #         - events
  #   design:
  #     view: card
  # - block: collection
  #   id: news
  #   content:
  #     title: Recent News
  #     subtitle: ''
  #     text: ''
  #     # Page type to display. E.g. post, talk, publication...
  #     page_type: news
  #     # Choose how many pages you would like to display (0 = all pages)
  #     count: 10
  #     # Filter on criteria
  #     filters:
  #       author: ''
  #       category: ''
  #       tag: ''
  #       exclude_featured: false
  #       exclude_future: false
  #       exclude_past: false
  #       publication_type: ''
  #     # Choose how many pages you would like to offset by
  #     offset: 0
  #     # Page order: descending (desc) or ascending (asc) date.
  #     order: desc
  #   design:
  #     # Choose a layout view
  #     view: card
  #     # Reduce spacing
  #     spacing:
  #       padding: [0, 0, 0, 0]
  - block: collection
    id: news
    content:
      title: Recent News
      count: 10
      filters:
        folders:
          - news
    design:
      view: news-list
    
  - block: resume-awards
    id: awards
    content:
      title: Awards
      username: me
  - block: cta-card
    demo: true # Only display this section in the HugoBlox Kit demo site
    content:
      title: 👉 Build your own academic website like this
      text: |-
        This site is generated by HugoBlox Kit - the FREE, Hugo-based open source website builder trusted by 250,000+ academics like you.

        <a class="github-button" href="https://github.com/HugoBlox/kit" data-color-scheme="no-preference: light; light: light; dark: dark;" data-icon="octicon-star" data-size="large" data-show-count="true" aria-label="Star HugoBlox/kit on GitHub">Star</a>

        Easily build anything with blocks - no-code required!

        From landing pages, second brains, and courses to academic resumés, conferences, and tech blogs.
      button:
        text: Get Started
        url: https://hugoblox.com/templates/
    design:
      card:
        # Card background color (CSS class)
        css_class: 'bg-gradient-to-br from-primary-500 via-primary-600 to-secondary-600 text-white shadow-2xl'
        css_style: ''
---
