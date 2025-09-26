blockchain_cert_verification/
│
├── blockchain.py         # Blockchain logic
├── streamlit_app.py      # Streamlit UI
├── certificate.json      # Persistent storage (optional)
└── README.md
import hashlib
import json
from datetime import datetime

class Block:
    def __init__(self, index, certificate, prev_hash):
        self.index = index
        self.timestamp = str(datetime.now())
        self.certificate = certificate
        self.prev_hash = prev_hash
        self.hash = self.compute_hash()

    def compute_hash(self):
        block_string = json.dumps({
            "index": self.index,
            "timestamp": self.timestamp,
            "certificate": self.certificate,
            "prev_hash": self.prev_hash
        }, sort_keys=True).encode()
        return hashlib.sha256(block_string).hexdigest()

class Blockchain:
    def __init__(self):
        self.chain = []
        self.create_genesis_block()

    def create_genesis_block(self):
        genesis_certificate = {"student": "Genesis", "course": "Genesis", "valid": True}
        genesis_block = Block(0, genesis_certificate, "0")
        self.chain.append(genesis_block)

    def add_block(self, certificate):
        prev_block = self.chain[-1]
        new_block = Block(len(self.chain), certificate, prev_block.hash)
        self.chain.append(new_block)

    def is_valid(self):
        for i in range(1, len(self.chain)):
            curr, prev = self.chain[i], self.chain[i-1]
            if curr.hash != curr.compute_hash() or curr.prev_hash != prev.hash:
                return False
        return True
        import streamlit as st
import json
from blockchain import Blockchain

# Load or initialize blockchain
try:
    with open("certificate.json", "r") as f:
        blockchain_data = json.load(f)
    blockchain = Blockchain()
    blockchain.chain = [blockchain.Block(**b) for b in blockchain_data]
except Exception:
    blockchain = Blockchain()

st.title("Blockchain Student Certificate Verification")

# Certificate Entry
st.header("Issue New Certificate")
name = st.text_input("Student Name")
course = st.text_input("Course Name")
if st.button("Add Certificate"):
    if not name or not course:
        st.warning("Please enter valid details")
    else:
        cert = {
            "student": name,
            "course": course,
            "issued_at": str(datetime.now())
        }
        blockchain.add_block(cert)
        # Save to file
        with open("certificate.json", "w") as f:
            json.dump([block.__dict__ for block in blockchain.chain], f, indent=4)
        st.success(f"Certificate Added for {name}")

# Certificate Search
st.header("Verify Certificate")
search_name = st.text_input("Search by Student Name")
if st.button("Verify"):
    results = blockchain.find_certificates(search_name)
    if results:
        for block in results:
            st.write(block.certificate)
            st.write(f"Block Index: {block.index}")
            st.write(f"Hash: {block.hash}")
    else:
        st.error("No certificate found for this student.")

# Blockchain Display
st.header("Blockchain Ledger (All Certificates)")
for block in blockchain.chain:
    with st.expander(f"Block {block.index}"):
        st.json(block.__dict__)


    def find_certificates(self, student_name):
        return [block for block in self.chain if block.certificate["student"].lower() == student_name.lower()]
