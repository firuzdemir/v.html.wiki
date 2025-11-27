# Clone the repo locally
git clone https://github.com/firuzdemir/v.html.git
cd v.html

# Add a placeholder file
echo "<!DOCTYPE html><html><body>Hello</body></html>" > index.html

# Stage and commit
git add index.html
git commit -m "Initial commit with placeholder file"
git push origin main
